# Inference Cycle

Scope v2.1 §6. Implemented in `inference/scheduler.py` and `inference/cycle.py`.

---

## The v2 problem

v2's schedule had Anemoi-Core products ready at **t+0:45**, consuming the GFS cycle named `t`. GFS 0.25° publishes roughly 3.5–4 hours after its cycle time. At t+0:45 that data does not exist.

The schedule was not tight. It was impossible.

---

## The v2.1 cycle

```
t+0:00   prefetch begins against already-staged t−6 NWP fields
t+0:45   TC-Vitals nominally arrives → cycle formally starts
t+1:20   vitals timeout: run on an extrapolated fix, flag vitals=estimated
t+1:40   products ready (nominal path)
t+2:27   products ready (worst case, standard profile)
t+3:00   NHC public advisory  ← the operative deadline
```

Two changes carry it.

### Cycle `t` consumes the `t−6` NWP cycle

The `t−6` cycle's 6-hour forecast is valid at `t` and published well before `t`.

```python
from anemoi.time_utils import select_nwp_cycle
sel = select_nwp_cycle(t, available_cycles={t, t - timedelta(hours=6)})
sel.nwp_cycle    # t − 6h, even though t was offered
sel.lag_hours    # 6
```

`select_nwp_cycle` **will not select the cycle named `t`** even if it appears in the available set. At `t` it does not exist, and selecting it silently is precisely the v2 error. Selection walks back in 6-hour steps from `t−6` to `t − max_lag_hours`.

> This matches operational reality at forecast centres: "current-cycle" NWP guidance in an NHC advisory package is itself from the previous synoptic run. Anemoi-Core makes the same trade explicitly rather than accidentally.

### The cycle is gated on the working fix, not the clock

The storm's current position is what the whole forecast is anchored to. Starting without it produces a forecast of a storm that is not where you think it is.

---

## What is actually available at `t`

§6.2.1, encoded in `data/availability.py`.

| Input | Available by | Used at cycle `t` |
|---|---|---|
| GOES imagery | t + ~5 min | Current, up to `t` |
| Buoy / C-MAN | t + ~15 min | Current, up to `t` |
| TC-Vitals / working fix | t + ~45–90 min | **Gating input — cycle starts when this lands** |
| GDAS/GFS 0.25° for cycle `t` | t + ~3.5–4 h | **Not used at `t`.** Cycle `t` uses the `t−6` analysis + its 6 h forecast valid at `t` |
| GEFS/EPS perturbations | t + ~4–6 h | `t−6` members valid at `t` |
| SST / OHC | ~1 day | Persisted from the previous day |

Availability is a **queryable model**, not an assumption. `AvailabilityOracle` is a protocol; `LatencyOracle` implements it from the registry's latency table with per-source overrides and outage injection:

```python
oracle = LatencyOracle()
oracle.set_arrival("besttrack_working", t, t + timedelta(hours=3))  # late fix
oracle.set_missing("gdas_gfs", t - timedelta(hours=6))              # outage
```

Every timing test is written against a configured oracle rather than a mocked clock, so an outage scenario is three lines — and a replay harness for a real season is a second implementation of the same protocol.

---

## Stage budgets

§6.2.2. Measured from **cycle start**, not from `t`.

### Standard profile

| Stage | Target | Max |
|---|---|---|
| Data assembly & QC gate | 10 min | 20 min |
| Preprocessing (regrid, storm-relative, features) | 15 min | 25 min |
| Deterministic inference (LSTM ∥ Transformer ∥ GNN ∥ CNN, then PINN) | 10 min | 18 min |
| Fusion → **Anemoi-Core out** | 2 min | 4 min |
| Anemoi-Spread diffusion (20 members; 50 relaxed) | 13 min | 25 min |
| Post-processing (cone, PDFs, RI flag) → **Anemoi-Spread out** | 5 min | 10 min |
| **Total** | **55 min** | **102 min** |

### Reduced profile — load shedding

| Stage | Target | Max |
|---|---|---|
| Data assembly | 8 min | 14 min |
| Preprocessing | 12 min | 18 min |
| Deterministic inference | 10 min | 16 min |
| Fusion | 2 min | 4 min |
| Anemoi-Spread diffusion (~10 members) | 6 min | 10 min |
| Post-processing | 4 min | 8 min |
| **Total** | **42 min** | **70 min** |

The saving is almost entirely Anemoi-Spread. A smaller ensemble is a real loss of tail resolution — it is a smaller loss than delivering nothing before the advisory goes out.

---

## Deriving the vitals timeout

The scope wrote the timeout as a flat **t+1:30**. That does not survive the arithmetic:

```
1:30 start + 1:10 reduced worst case = 2:40 finish
3:00 advisory − 2:40 = 20 min margin.  Required: 30.  Short by 10.
```

`derive_vitals_timeout()` computes it from the budget instead:

```
timeout = advisory_offset − reduced_worst_case − margin
        = 3:00 − 1:10 − 0:30
        = 1:20
```

Deriving rather than asserting keeps the three numbers consistent when any one is retuned. Change a stage budget and the timeout follows. `test_vitals_timeout_is_derived_not_asserted` pins it.

---

## Load shedding

When the cycle starts late enough that the standard profile would breach the margin, `plan_cycle` switches to `REDUCED_BUDGETS` and sets `load_shed`:

```python
plan = plan_cycle(t, oracle)
plan.load_shed                   # True after a late fix
plan.meets_advisory_deadline     # True — shedding restored the margin
plan.degraded                    # True
```

`allow_load_shedding=False` disables it. `test_load_shedding_can_be_disabled_and_then_the_deadline_is_missed` documents the trade explicitly rather than leaving it implied.

`plan.requested_ensemble_members` is what actually makes the reduction real: `DEFAULT_ENSEMBLE_MEMBERS` (20) normally, `REDUCED_ENSEMBLE_MEMBERS` (10) once `load_shed` is set. `run_cycle` passes it to the ensemble generator on every call, and to the climatological fallback if the generator raises — so a shed cycle actually runs a smaller ensemble rather than just carrying a flag that nothing downstream reads. A shed cycle also gets `load_shed:members=N` appended to `CycleOutput.flags`, consistent with "degradation is always flagged, never silent."

---

## Running a cycle

```python
from anemoi.inference.scheduler import plan_cycle
from anemoi.inference.cycle import run_cycle

plan = plan_cycle(t, oracle)
output = run_cycle(plan, initial_fix, deterministic_fn, ensemble_fn)
output.payload()
```

`ensemble_fn` takes the deterministic forecast **and** the requested member count: `Callable[[DeterministicForecast, int], list[EnsembleMember]]`. A caller that also accepts a user-requested size (the CLI's `--members`, the API's `members` field) should pass `min(user_requested, n)` so a user ceiling is still honored but load shedding's reduction can never be overridden upward.

Guardrails run before any model:

- the initial fix must not be `FINAL` quality
- the fix's valid time must match the cycle
- every source the plan resolved must be operational-role
- if the plan expects an extrapolated fix, the supplied fix must actually be `ESTIMATED`

### A real `deterministic_fn`, not just the synthetic demo one (#78)

`run_cycle`'s own `deterministic_fn(plan, initial_fix)` signature has no room for a real `Track` (only the current `Fix`), so `training.real_inference_cycle.build_real_deterministic_fn(track, registry, checkpoint_store, cache_dir)` closes over the storm's real known history and returns a real closure matching that signature. For each of LSTM/CNN/Transformer/GNN it loads the registered staging/production checkpoint (`training.real_inference.load_trained_model`, reconstructing the exact architecture from a real `arch_params` registry tag — checkpoints only ever save `state_dict()`, never the architecture that produced it), builds its real live feature (`training.real_inference_live.build_live_<model>_x` — every existing training-time builder is built on `iter_stage_windows`, which discards exactly the kind of window live inference always is: one with no future fix to compute a target from), runs a real forward pass, and un-standardizes back to real units using the version's own `x_mean`/`x_std`/`y_mean`/`y_std` tags (also only ever recorded starting with #78 — real inference is mathematically wrong without the exact stats a specific checkpoint's weights were trained against).

The four models combine via the real, existing non-learned inverse-error consensus (`fusion_weights` above), not the learned `ConsensusFusion` model — that one has a fixed `n_models=5` and needs all five Group 1 predictions to run at all, same as the diffusion ensemble (`real_latents.extract_joint_latents`). PINN's own live feature builder needs its candidate-generator LSTM's forecast converted to absolute coordinates first (its own separate real piece) and, along with the learned fusion/diffusion paths it unblocks, is scoped as a follow-up rather than attempted alongside this. `demo_state.py`'s synthetic ingestion (real HURDAT2/GDAS/GOES fetching for a *current* storm) is a separate, sibling gap — this closes "can the system run a real trained model," not "does it have real live data to run one against."

### Dissemination payload

```json
{
  "cycle": "20260806_06Z",
  "issued_at": "2026-08-06T07:40:00+00:00",
  "advisory_deadline": "2026-08-06T09:00:00+00:00",
  "nwp_cycle_lag_hours": 6,
  "vitals": "observed",
  "ensemble_size": 20,
  "rapid_intensification": false,
  "ri_probability": 0.0,
  "cone": [
    {"lead_hours": 12, "lat": 23.347, "lon": -73.127,
     "radius_nm": 13.4, "basis": "ensemble"}
  ],
  "flags": []
}
```

`basis` tells a consumer whether a cone segment came from ensemble spread or fell back to climatology. `flags` is empty on a clean cycle — see [Degraded Modes](Degraded-Modes).

---

## Post-processing

`inference/postprocess.py` produces the §6.1 product suite: cone, intensity PDF (10/25/50/75/90 percentiles per lead), landfall probability, rapid-intensification flag (≥30 kt gain in 24 h; alert at ≥30% of members).

### The cone guard

NHC's official cone is built from *historical* official-forecast error percentiles, not from current ensemble spread. A cone drawn from a model's own spread is only honest if that spread is calibrated.

Calibration **cannot be measured at forecast time** — there is no observation yet. `spread_skill` is a post-hoc verification tool only.

`build_cone` uses a real-time proxy instead: the ensemble radius at the longest lead against the climatological radius. Below 50% of climatology, it falls back to climatological radii and says so in the notes.

> An ensemble dramatically tighter than climatology five days out is displaying the underdispersion signature of a diffusion model over-anchored to its deterministic conditioning — and that is exactly when under-drawing the cone would matter most.

Also falls back when fewer than 10 members are available.

---

Related: [Degraded Modes](Degraded-Modes) · [Operations Runbook](Operations-Runbook) · [Data Sources](Data-Sources) · [Decision Log](Decision-Log)

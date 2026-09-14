# Decision Log

What changed between scope v2 and v2.1, and what changed again during implementation. Each entry names the defect, the fix, and where the fix is enforced.

---

## v2 → v2.1

### 1. Train/serve skew (§4.6) — *major*

**Defect.** Models trained on ERA5 reanalysis and final HURDAT2, served on GFS analyses and real-time ATCF. Permanent distribution shift presented as a fallback.

**Fix.** Two-stage curriculum: ERA5 pretrains, GDAS fine-tunes and serves. Roles on every source. Promotion evaluated on Stage B only.

**Enforced by** `sources.assert_not_operational`, `curriculum.assert_deployable`, `registry.register`, `promotion.evaluate_promotion`.

### 2. Best-track leakage (§4.1, §4.6.2) — *major*

**Defect.** HURDAT2 is post-season reanalysed and smoothed; models fed operational ATCF would degrade against it.

**Fix.** Working and final treated as distinct products. Working is a model input; final is labels only. A noise emulator reconstructs working-quality inputs for historical Stage B.

**Enforced by** `besttrack.assert_input_safe`, `TrackQuality`, `StageSpec.__post_init__`.

### 3. Test-set contamination (§5.3, §8.1) — *major*

**Defect.** §5.3 Stage 6 promoted on **test** metrics; §8.1 re-validated on test storms pre-season. Repeated selection against a held-out set destroys the unbiasedness it was reserved for.

**Fix.** Promotion decided on validation. The test set is metered by an explicit budget requiring written justification.

**Enforced by** `promotion.evaluate_promotion`, `promotion.TestSetBudget`.

### 4. Fragile latent coupling (§5.5, §5.7) — *major*

**Defect.** The drift trigger said "retrain affected model only," silently invalidating diffusion and fusion, which train on Group 1 latents. Nothing errors — the ensemble just gets worse in an unattributable way.

**Fix.** Latent signatures on the Group 1 set. Derived models record what they trained against. Pinning refuses an incoherent set; triggers cascade automatically.

**Enforced by** `registry.latent_signature`, `registry.pin_set`, `triggers.expand_jobs`.

### 5. Infeasible cycle timing (§6.2) — *major*

**Defect.** "00:45 Anemoi-Core ready" assumed same-cycle GFS. GFS 0.25° publishes ~3.5–4 h after cycle time. Not tight — impossible.

**Fix.** Cycle `t` consumes the `t−6` cycle. Cycle gated on TC-Vitals arrival. Delivery targeted ahead of the t+3:00 advisory, which is the operative deadline.

**Enforced by** `time_utils.select_nwp_cycle`, `data.availability`, `inference.scheduler`.

### 6. Retention contradicted the training plan (§4.1, §9.2) — *moderate*

**Defect.** 1-year GOES and 2-year GFS retention against 1980–2025 splits. Also GOES-16/17 named, outdated for 2026.

**Fix.** Raw imagery stays rolling for cost; storm-relative crops retained permanently. GOES-18/19 operational, older satellites in the archive.

### 7. Split criteria contradicted themselves (§4.4) — *moderate*

**Defect.** "Storm-wise, not time-wise" while defining splits by year ranges.

**Fix.** It is in fact both, and both properties are worth keeping. `assert_no_leakage` asserts storm-wise disjointness **and** chronological ordering.

### 8. Pipeline-order omissions (§5.1, §6.1, §3.6) — *moderate*

**Defects.** Fusion missing from the sequential order. PINN missing from the inference flow. PINN's "Input" listed governing equations — they are loss constraints.

**Fix.** Fusion added to both orders; PINN placed as the corrector before fusion output; `physics_residuals()` separated from the forward pass, with the corrector zero-initialised so it starts as the identity.

### 9. Version mismatch — *minor*

Filename said v2, header said v1.1. Now consistent at v2.1.

### 10. Absolute targets may trail the baseline (Appendix B) — *flagged, not fixed*

v2's `<75 nm @ 48 h` may already be behind current NHC official performance (~55–65 nm). Flagged for re-baselining; **beat-rate metrics remain the primary criteria** because they measure against a live baseline.

---

## Raised in review, still open

These were not defects with a clean fix. They are risks worth tracking. See [Roadmap](Roadmap).

- **Sample size.** ~10–15k synoptic fixes total is thin for a 6-layer transformer and a diffusion model.
- **Ensemble underdispersion.** Anemoi-Spread conditioned on Anemoi-Core latents will tend to underdisperse at recurvature, where the distribution is bimodal.
- **Mid-storm model churn.** Addressed for the nightly refresh; the general principle (pin during storms) is worth extending.
- **HPA scales pods, not nodes.** Autoscaling a training job on a fixed-size cluster accomplishes nothing.

---

## Found during implementation

Both are places where the arithmetic did not agree with the v2.1 text.

### 11. The vitals timeout is ~10 minutes too generous

**Defect.** §6.2.2 wrote the timeout as a flat `t+1:30`. With the reduced-ensemble profile's 70-minute worst case and a 30-minute advisory margin, a cycle starting at t+1:30 finishes at t+2:40 — a **20**-minute margin.

**Fix.** Derive it: `advisory_offset − reduced_worst_case − margin` = 3:00 − 1:10 − 0:30 = **t+1:20**. Deriving rather than asserting keeps the three numbers consistent when any one is retuned; change a stage budget and the timeout follows.

Also added the reduced-ensemble **load-shedding** profile so a late fix sheds members rather than missing the advisory.

**Enforced by** `scheduler.derive_vitals_timeout`, `test_vitals_timeout_is_derived_not_asserted`.

### 12. `spread_skill` cannot gate a cone at forecast time

**Defect.** The natural implementation of "only draw an ensemble cone if the spread is calibrated" calls `spread_skill`. But calibration requires an observation, and at forecast time there is none. `spread_skill` is a **post-hoc verification tool only**.

**Fix.** `build_cone` uses a real-time proxy: ensemble radius at the longest lead versus the climatological radius. Below 50% of climatology it falls back to climatological radii and records why in the notes.

An ensemble dramatically tighter than climatology five days out is displaying the underdispersion signature of a diffusion model over-anchored to its conditioning — and that is exactly when under-drawing the cone matters most.

### 14. The Appendix B absolute targets are further off than v2.1 admits

**Defect.** v2.1's Appendix B note said recent NHC 48 h track errors of "~55–65 nm" suggest the absolute targets "may trail" the baseline. The verification record is harsher: NHC official 48 h Atlantic track error was **45.4 n mi in 2024** (a record) and **53.4 n mi in 2025**, with NOAA's own GPRA target for 2026 at 51.0 n mi.

Against a 45–55 nm baseline, a production threshold of 90 nm would admit a system roughly twice as bad as the incumbent.

**Status: flagged, not fixed.** The beat-rate gate is what prevents that admission, which is why it is the primary criterion. The absolute thresholds should be re-derived from the verification database rather than adjusted by intuition. Two related points belong in the verification layer: the baseline has moved ~75% over twenty years, so a fixed threshold is meaningless across a multi-decade backtest; and NHC normalises by season difficulty using CLIPER5, which beat rate alone does not capture. See [References](References).

### 13. Flag inflation from opportunistic feeds — *minor*

**Defect.** Treating dropsonde and microwave as "optional" meant every cycle without aircraft recon shipped marked degraded, which destroys the flag's information content.

**Fix.** A third tier. `InputStatus.opportunistic` separates "normally missing" from "unexpectedly missing"; only the latter flags.

---

## Implementation → rebrand

### 14. Two product names for one platform — *naming*

**Defect.** "AEOLUS / MERIDIAN" named two engines and no platform. Every sentence had to carry both names or pick one and mislead; the package was `aeolus`, the project `aeolus-meridian`, and the ensemble generator was named after lines of longitude, which describes nothing it does. There was no word for the whole system.

**Fix.** The platform is **Anemoi** — the Greek wind gods, many winds producing one forecast. The engines become modules of it: `AEOLUS` → **Anemoi-Core**, `MERIDIAN` → **Anemoi-Spread**, the consensus layer → **Anemoi-Fusion**. Each model architecture is personified as one of the six wind gods, and that god name — not the architecture — is the identifier in MLflow experiments, run tags, status badges and API paths.

**Enforced by** `anemoi.branding` (the single god ↔ architecture mapping), `tests/test_branding.py`. Package renamed `aeolus` → `anemoi`; CLI `aeolus` → `anemoi`; MLflow experiments `aeolus_lstm/` → `boreas/`, `meridian_diffusion/` → `skiron/`, and so on.

**Why the mapping lives in code.** The god names are not decoration — they appear in experiment names that post-mortems search on. A naming convention that exists only in documentation drifts silently; `branding.god()` raises `KeyError` on an unknown name rather than guessing, so a typo fails at the point of use instead of producing an unfindable run.

**Migration note.** Anything importing `aeolus.*` or invoking the `aeolus` CLI breaks on upgrade. There is deliberately no compatibility shim: the rename happened before external consumers existed, and a shim would have kept both names alive in documentation indefinitely.

---

## Design decisions worth stating

Not corrections — choices made during implementation that a future reader might otherwise second-guess.

**Availability is a queryable model, not an assumption.** `AvailabilityOracle` is a protocol. Timing tests configure an oracle rather than mocking a clock, so an outage scenario is three lines and a real-season replay harness is a second implementation of the same interface.

**Degradation is always flagged.** Every fallback appends to `CycleOutput.flags` and surfaces in the payload. A forecaster who cannot distinguish a full-ensemble cycle from a climatological-fallback cycle will eventually treat both the same way.

**The fusion weight floor.** No model is ever fully zeroed. Mid-season there may be only a handful of verifying storms; a model discarded on three cases is unrecoverable for the season.

**Six checks for one policy.** Each guards a different entry point. Any one being bypassed still leaves the others.

**Torch is optional.** The policy logic must remain importable and testable without a GPU, because that is the layer most worth running in CI on every commit.

---

Related: [Branding and Naming](Branding) · [References](References) · [Train/Serve Consistency](Train-Serve-Consistency) · [Inference Cycle](Inference-Cycle) · [Roadmap](Roadmap)

# API

Scope v2.1, Branding Brief §2.3. `Anemoi-API` — the developer interface,
implemented in `anemoi.api`. See [docs/api.md](https://github.com/jasonkolodziej/anemoi/blob/main/docs/api.md)
for the design policy this page's contract is bound to.

---

## What it is, and is not

A FastAPI service over the operational logic documented elsewhere on this
wiki — [Inference Cycle](Inference-Cycle),
[Model Registry](Model-Registry),
[Monitoring](Monitoring),
[Retraining Triggers](Retraining-Triggers).
It disseminates what `anemoi.inference` already computes over HTTP instead of
stdout; it adds no data source and no forecast skill. Storms are synthetic
(`anemoi.data.synthetic`) until real ingestion is wired — see
[Roadmap](Roadmap).

---

## Running it

```
uv sync --extra api
uv run python -m anemoi.api --reload     # http://127.0.0.1:8000/docs
```

CORS defaults to `http://localhost:5173` (a SvelteKit dev server); override
with `ANEMOI_API_CORS_ORIGINS`. Auth is a single header,
`X-Anemoi-Api-Key`, checked only when `ANEMOI_API_KEY` is set.

---

## Endpoints

All paths are prefixed `/v1`.

### Meta

| Method | Path | What it does |
|---|---|---|
| GET | `/health` | Status, API version, anemoi version, whether torch is installed |
| GET | `/models` | The six wind gods + Fusion — a console's design-token source |
| GET | `/sources` | The §4.1 data source registry, same rows as `anemoi sources` |

### Schedule

| Method | Path | What it does |
|---|---|---|
| GET | `/schedule?date=YYYY-MM-DD&worst_case=false` | The day's four cycles with full stage timelines — HTTP form of `anemoi schedule` |

### Storms

| Method | Path | What it does |
|---|---|---|
| GET | `/storms` | Every storm the demo state knows about |
| GET | `/storms/{id}` | Storm detail: latest fix, full history, cycles already run |
| POST | `/storms/{id}/cycles` | Runs one forecast cycle — the only mutating route in v1 |
| GET | `/storms/{id}/cycles/{cycle}` | Retrieves a previously run cycle; `404` if it hasn't been run |

### Registry

| Method | Path | What it does |
|---|---|---|
| GET | `/registry` | One entry per tracked model, with version history |
| GET | `/registry/{model}` | Scoped to one model |
| GET | `/registry/pins/active` | The currently pinned model set (§5.7) — `null` if nothing's pinned |

### Monitoring

| Method | Path | What it does |
|---|---|---|
| GET | `/monitoring/drift` | Feature drift for all seven tracked models in one call |
| GET | `/monitoring/drift/{model}` | Scoped to one model |
| GET | `/monitoring/skew?lead_hours=48` | The ERA5T-vs-operational paired audit (§4.6.3) |

### Retraining

| Method | Path | What it does |
|---|---|---|
| GET | `/retraining/triggers` | What `evaluate_all()` would schedule right now, cascade included. Read-only — see [docs/api.md](https://github.com/jasonkolodziej/anemoi/blob/main/docs/api.md) for why |

### Stream

| Method | Path | What it does |
|---|---|---|
| WS | `/storms/{id}/stream` | Pushes each cycle result as it's run, in-process polling reference implementation |

---

## The dissemination payload

Every cycle response's `payload` field is exactly `CycleOutput.payload()` —
the same shape documented on [Inference Cycle](Inference-Cycle#dissemination-payload):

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
  "cone": [{"lead_hours": 12, "lat": 23.347, "lon": -73.127, "radius_nm": 13.4, "basis": "ensemble"}],
  "flags": []
}
```

### Extended products

`ForecastProducts` computes more than `payload()` sends. v1 exposes the rest
as a sibling `products` field on the same response:

```json
{
  "deterministic_track": [{"lead_hours": 12, "lat": 23.35, "lon": -73.13, "wind_kt": 88.6}],
  "contributors": {"lstm": 0.2, "transformer": 0.35, "gnn": 0.25, "cnn": 0.2},
  "per_model_tracks": {
    "lstm": [{"lead_hours": 12, "lat": 23.41, "lon": -73.20, "wind_kt": 86.9}]
  },
  "missing_model_reasons": {
    "pinn": "no real live feature, checkpoint, or env standardisation stats"
  },
  "intensity_pdf": [{"lead_hours": 12, "p10": 74.2, "p25": 81.0, "p50": 88.6, "p75": 95.1, "p90": 102.3}],
  "landfall_probability": null,
  "notes": [],
  "degraded": false
}
```

`per_model_tracks` is each contributing model's own track before fusion, keyed the same as `contributors` — real, not derived after the fact (see [Inference Cycle](Inference-Cycle#a-real-deterministic_fn-and-ensemble_fn-not-just-the-synthetic-demo-ones-78-85)). Empty (`{}`) for the synthetic fallback and demo cycles.

`missing_model_reasons` is the mirror image — why each Group 1 model that *isn't* in `contributors`/`per_model_tracks` was skipped, keyed the same way. Real, not derived after the fact: also previously computed and then discarded unless every model failed. Empty (`{}`) for the synthetic fallback and demo cycles, same as `per_model_tracks`.

### Flag vocabulary

See [docs/api.md](https://github.com/jasonkolodziej/anemoi/blob/main/docs/api.md#the-flag-vocabulary)
for the full table — `vitals=estimated`, `nwp_stale={n}h`, `missing:{source}`,
`spread_fallback:{type}`, plus two ensemble-quality notes. Treat an
unrecognised flag as "degraded, reason opaque," not as an error.

---

## Errors

| Condition | Status |
|---|---|
| Unknown storm, cycle, or model | `404` |
| Bad input (`CycleError`, malformed date) | `400` / `422` |
| Missing/bad API key (when enabled) | `401` |

Errors are the same exception messages `anemoi`'s own guardrails raise —
`CycleError`, `RegistryError`, `KeyError` from `branding.god()` — not
re-worded for the API.

---

Related: [Inference Cycle](Inference-Cycle) · [Model Registry](Model-Registry) · [Monitoring](Monitoring) · [Retraining Triggers](Retraining-Triggers) · [Getting Started](Getting-Started)

---

**Anemoi** · [anemoi.systems](https://anemoi.systems) · Scope v2.1 · Reference implementation `anemoi` v2.1.0

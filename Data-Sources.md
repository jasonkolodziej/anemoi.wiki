# Data Sources

Scope v2.1 §4.1. Implemented as `src/aeolus/data/sources.py`.

Every source carries an explicit **real-time latency** and a **role**. The inference schedule is derived from the latency column, not from assumed availability — that derivation is what v2 got wrong. See [Inference Cycle](Inference-Cycle).

---

## Roles

The role is load-bearing, not documentation. `operational_sources()` is what the inference scheduler is allowed to read, and `assert_not_operational()` is the guard that keeps reanalysis out of the production path.

| Role | Meaning |
|---|---|
| `OPERATIONAL` | Read live during a forecast cycle, and used for Stage B fine-tuning |
| `PRETRAIN_ONLY` | Stage A pretraining only. **Never** read during a cycle |
| `LABELS_ONLY` | Supervision targets and verification. **Never** a model input |

```python
from aeolus.data import sources
sources.assert_not_operational("era5")
# OperationalUseError: source 'era5' has role 'pretrain_only' and must not be
# read during a forecast cycle (Scope v2.1 §4.6). Use the operational
# equivalent: gdas_gfs
```

---

## Registry

| Source | Provider | Latency | Role | Format | Retention |
|---|---|---|---|---|---|
| `besttrack_working` | [NHC ATCF (a-/b-deck, TC-Vitals)](https://ftp.nhc.noaa.gov/atcf/) | ~45–90 min | Operational | ATCF text | Permanent |
| `besttrack_final` | [NHC / NOAA (HURDAT2)]() | Post-season | **Labels only** | CSV / ATCF | Permanent |
| `gdas_gfs` | [NOAA NOMADS](https://nomads.ncep.noaa.govcd) | ~3.5–4 h | Operational | GRIB2 | 2015– archived; rolling 2 yr hot |
| `era5` | [Copernicus CDS](https://cds.climate.copernicus.eu) | ~5 days (ERA5T) | **Pretrain only** | GRIB / NetCDF | Rolling 10 yr + permanent storm extracts |
| `goes` | [NOAA AWS / GCS (GOES-18/19)](https://registry.opendata.aws/noaa-goes/) | ~5–20 min | Operational | NetCDF / Zarr | Rolling 1 yr raw; permanent crops |
| `ndbc` | [NDBC buoy / C-MAN](https://www.ndbc.noaa.gov) | ~15 min–1 h | Operational | JSON / NetCDF | Rolling 3 yr |
| `dropsonde` | [NOAA / AFRC] `Seek source` | Event-driven, 1–3 h | Operational (opportunistic) | BUFR / NetCDF | Permanent |
| `microwave` | [RSS / CIMSS] `Seek source` | 1–4 h, orbit-dependent | Operational (opportunistic) | HDF5 | Rolling 2 yr + permanent crops |
| `sst_ohc` | [NOAA / Copernicus] | ~1 day | Operational | NetCDF | Rolling 5 yr |
| `ensemble_perturbations` | [GEFS / ECMWF EPS]`` | ~4–6 h | Operational | GRIB2 | Rolling 1 yr |

**Retention note.** Raw imagery retention stays rolling for cost, but storm-relative crops are retained permanently so the CNN training archive grows beyond the rolling window. This reconciles the retention policy with the multi-decade splits — v2's 1-year GOES retention contradicted its own 1980–2025 training plan.

> GOES-16/17 in v2 are superseded. GOES-18/19 are the operational pair as of 2026; the older satellites remain in the training archive.

---

## The best-track split

Two products share the name "best track" and conflating them is the leakage bug the working/final distinction exists to prevent.

| | Working (a-/b-deck, TC-Vitals) | Final (HURDAT2) |
|---|---|---|
| Available | ~45–90 min after synoptic time | After the season |
| Built from | Whatever data was on hand | Aircraft, scatterometer, satellite reanalysis |
| Quality | Noisy, quantised (0.1°, 5 kt) | Smoothed, systematically cleaner |
| Permitted use | **Model input** and Stage B fine-tune input | **Labels and verification only** |

A model trained on final-quality history and served working-quality history has been trained on a signal that does not exist at inference time.

Enforcement lives in `data/besttrack.py`:

```python
from aeolus.data.besttrack import assert_input_safe
assert_input_safe(fixes)   # raises if any fix has quality FINAL
```

`TrackQuality` has four values: `WORKING`, `FINAL`, `EMULATED` (working-quality synthesised from final for historical Stage B), and `ESTIMATED` (extrapolated because the real fix was late).

---

## Operational vs opportunistic

Availability distinguishes three tiers, because collapsing them destroys the meaning of the degradation flag.

| Tier | Sources | Absence means |
|---|---|---|
| **Required** | `besttrack_working`, `gdas_gfs` | Cycle cannot run |
| **Optional** | `goes`, `ndbc`, `sst_ohc`, `ensemble_perturbations` | Cycle degrades, flagged |
| **Opportunistic** | `dropsonde`, `microwave` | Normal. **No flag** |

Aircraft reconnaissance only flies for threatening storms, and a microwave overpass either happened in the window or did not. Flagging their routine absence would mark every cycle degraded and the flag would stop carrying information. `InputStatus.opportunistic` separates "normally missing" from "unexpectedly missing".

---

Related: [Data Pipeline](Data-Pipeline) · [Train/Serve Consistency](Train-Serve-Consistency) · [Inference Cycle](Inference-Cycle)

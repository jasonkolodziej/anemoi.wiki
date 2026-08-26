# Verification Metrics

Scope v2.1 §7.3, Appendix B. Implemented in `metrics/track.py` and `metrics/probabilistic.py`.

Track error is great-circle distance in nautical miles, because that is the unit NHC verification uses. Intensity error is **signed** in knots so bias is recoverable. Errors are reported **per lead time** — a model can be excellent at 24 h and useless at 96 h, and a single averaged number hides exactly that.

Lead times verified: **12, 24, 36, 48, 72, 96, 120 h**.

---

## Deterministic

```python
from aeolus.metrics.track import verify, to_metric_dict
stats = verify(pairs)              # dict[lead_hours, LeadTimeStats]
to_metric_dict(stats)              # flattened to MLflow metric names
```

| Metric | Definition |
|---|---|
| `track_mae_nm` | Mean great-circle distance, forecast to observed |
| `track_rmse_nm` | Root mean square of the same |
| `intensity_mae_kt` | Mean absolute wind error |
| `intensity_bias_kt` | **Signed** — positive means the forecast was too strong |
| `cross_track_bias_nm` | **Positive = forecast right of observed motion** |
| `along_track_bias_nm` | **Positive = forecast ahead of the storm** |

The cross/along decomposition is what makes a bias diagnosable. A fast bias and a rightward bias have completely different causes and completely different fixes.

### Beat rate

```python
beat_rate(candidate_errors, baseline_errors)
```

Fraction of cases where the candidate error is **strictly** smaller. **Ties count as losses** — a model that matches NHC has not beaten it.

### Diebold–Mariano

```python
stat, p = diebold_mariano(candidate_errors, baseline_errors)
```

Tests whether a difference in forecast accuracy is statistically significant. A negative statistic favours the candidate.

> **Caveat, stated in the docstring and worth repeating:** this uses a lag-0 variance estimate, adequate for storm-wise independent samples. Serially-correlated 6-hourly fixes from a single storm should be aggregated to **one case per storm** first, or the test is anti-conservative. Minimum 8 cases.

---

## Probabilistic — MERIDIAN

### CRPS

```python
crps_ensemble(members, observation)
crps_series(members_2d, observations)
```

Fair estimator: `mean|xᵢ − y| − ½·mean|xᵢ − xⱼ|`. Lower is better; for a single member it reduces to absolute error.

### Brier score

For binary events such as landfall. Zero is perfect.

### Spread–skill ratio

**The one to watch.** Ensemble spread against ensemble-mean RMSE.

```python
ss = spread_skill(members, observations)
ss.ratio            # ~1.0 when well calibrated
ss.underdispersed   # ratio < 0.8  — over-confident
ss.overdispersed    # ratio > 1.25
```

Underdispersion is the characteristic failure of an ensemble conditioned on a deterministic guess — see [Model Catalog](Model-Catalog). A ratio well under 1 is what that failure looks like numerically, and it should be tracked **per lead time** from the first backtest.

> **This is a post-hoc tool.** It requires an observation, so it cannot gate a cone at forecast time. `build_cone` uses an ensemble-radius-vs-climatology proxy instead. See [Inference Cycle](Inference-Cycle).

### Rank histogram

Talagrand histogram, `n_members + 1` bins. Flat indicates calibration; a **U shape indicates underdispersion**.

### Reliability

Returns bin centres, observed frequency and counts for a reliability diagram.

---

## Success metrics

Appendix B.

| Metric | Target | Production threshold |
|---|---|---|
| 48 h track error | < 75 nm | < 90 nm |
| 72 h track error | < 120 nm | < 150 nm |
| 120 h track error | < 200 nm | < 250 nm |
| 48 h intensity error | < 10 kt | < 15 kt |
| 72 h intensity error | < 15 kt | < 20 kt |
| **NHC consensus beat rate** | **> 55% at 48 h** | **> 50% at 48 h** |
| **ECMWF beat rate** | **> 50% at 72 h** | **> 45% at 72 h** |
| Ensemble CRPS | < 0.3 normalised | < 0.4 |
| Inference pipeline uptime | > 99.5% | > 99% |
| Training cycle (parallel) | < 60 h | < 72 h |
| Training cycle (sequential) | < 120 h | < 144 h |

### Read the absolute numbers with caution

> Lead times are measured from synoptic time `t` with `t−6` NWP as input. The absolute track and intensity targets **should be re-baselined against the latest NHC verification report before being locked** — recent official 48 h track errors of roughly 55–65 nm suggest the v2 absolute targets may already trail the consensus baseline.
>
> **The beat-rate metrics remain the primary success criteria**, because they measure against a live baseline rather than a number written down in 2026.

`DEFAULT_THRESHOLDS` in `training/promotion.py` encodes the production column. The beat-rate gate is the one carrying the real claim.

---

Related: [Experiment Tracking](Experiment-Tracking) · [Training Architecture](Training-Architecture) · [Inference Cycle](Inference-Cycle)

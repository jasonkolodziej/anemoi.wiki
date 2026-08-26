# Monitoring

Scope v2.1 §4.6.3, §8.3. Implemented in `monitoring/skew.py` and `monitoring/drift.py`.

Three independent signals, each answering a different question.

| Signal | Question | Module |
|---|---|---|
| **Skew audit** | Has the operational input distribution moved away from what Stage B fitted? | `monitoring/skew` |
| **Feature drift** | Are live features off the training manifold? | `monitoring/drift` |
| **Validation loss** | Is the model getting worse on data we have labels for? | `monitoring/drift` |

---

## Skew audit

The check that makes the [train/serve policy](Train-Serve-Consistency) self-checking. Without it, train/serve skew is a thing we asserted we fixed in a document.

**How it works.** Roughly five days after each cycle, ERA5T becomes available for that synoptic time. The deterministic stack is re-run on ERA5T inputs and compared against what the operational GDAS-driven run produced. A growing gap means the fine-tuning stage has gone stale relative to whatever NCEP changed in the operational system.

```python
from aeolus.monitoring.skew import SkewMonitor, SkewSample, audit_due

audit_due(target_time, now)          # True once ERA5T should be usable
monitor = SkewMonitor()
monitor.record(sample)
report = monitor.report(now, lead_hours=48)
```

| Parameter | Default |
|---|---|
| Audit delay | 5 days |
| Rolling window | 14 days |
| Minimum samples | 8 |
| Alert: mean 48 h track delta | > 15 nm |
| Alert: mean 48 h intensity delta | > 4 kt |

**`report()` returns `None` below the sample minimum** rather than a noisy estimate. With a handful of storms a fortnight, a two-sample "mean" would fire the retrain trigger on one unusual case.

The intensity delta is **signed** — positive means the operational run was stronger — so a systematic bias is distinguishable from noise. `mean_abs_intensity_delta_kt` drives the alert; `intensity_bias_kt` tells you which direction.

**Response:** a Stage B re-fine-tune of the affected model, plus the derived-model cascade. See [Retraining Triggers](Retraining-Triggers).

**Metrics:** `skew_track_delta_nm_48h`, `skew_intensity_delta_kt_48h`.

**Housekeeping:** `monitor.prune(now)` drops samples older than twice the window.

---

## Feature drift

Compares live feature distributions against a reference — which **must** be the Stage B distribution:

```python
ReferenceDistribution.fit(samples, Flavor.ERA5_PRETRAIN)
# DriftError: drift reference must be the Stage B (gdas_finetune)
# distribution, got era5_pretrain (§4.6.3)
```

Comparing live GDAS features to ERA5 statistics would show a large constant offset that is not drift at all. It would either fire permanently or be tuned until it never fires. This is a small change from v2 with a large consequence.

Two independent signals per feature:

| Signal | Default threshold | Usually means |
|---|---|---|
| Standardised mean shift | \|shift\| > 2.0 σ | Model pushed off its training manifold |
| Variance ratio | > 3× or < ⅓ | Upstream feed returning a constant, or a units change |

```python
report = detect_feature_drift(reference, live_features)
report.alert       # bool
report.drifted     # tuple of FeatureDrift
report.summary()   # "2 drifted feature(s) over 200 samples;
                   #  worst shear_magnitude_kt shift +4.13 sigma"
```

Minimum 30 live samples. Live feature count must match the reference.

In production this is Evidently AI or an equivalent; the implementation here is dependency-free so it runs in CI.

---

## Validation loss

The §5.5 drift trigger, implemented directly:

```python
monitor = ValidationLossMonitor(threshold_fraction=0.15, consecutive_required=3)
monitor.observe(val_loss)   # returns True when the trigger fires
```

Loss above `baseline × 1.15` for **three consecutive checks**. A single recovery resets the count — `test_a_recovery_resets_the_consecutive_count`.

---

## Dashboards

§8.3.

- **Model performance:** Grafana displaying real-time track/intensity errors against NHC and ECMWF baselines, per lead time
- **Data drift:** Evidently AI reports comparing incoming feature distributions to the Stage B distribution
- **Cycle health:** flag rates over time — `vitals=estimated`, `nwp_stale`, `meridian_fallback`, `load_shed`

That last one is worth building early. A single degraded cycle is routine; a rising rate is a leading indicator that the vitals feed, the NWP transfer or the compute envelope needs attention before it becomes an outage.

---

Related: [Train/Serve Consistency](Train-Serve-Consistency) · [Retraining Triggers](Retraining-Triggers) · [Operations Runbook](Operations-Runbook)

# Retraining Triggers

Scope v2.1 §5.5, with the §5.7 dependency correction. Implemented in `training/triggers.py`.

---

## Trigger table

| Trigger | Condition | Action | Mode |
|---|---|---|---|
| **Scheduled** | 1st of every month | Full retraining on expanded dataset | Parallel |
| **Seasonal** | May 1 (Atlantic season prep) | Retrain all models on latest history | Parallel |
| **Drift** | Validation loss up >15% over 3 consecutive checks | Retrain the affected model **+ cascade** | Sequential (isolated) |
| **Skew** | Rolling 14-day skew delta over threshold (§4.6.3) | **Stage B re-fine-tune only** + cascade | Sequential |
| **Data volume** | >500 new synoptic times since last training | Incremental retraining, warm-start | Parallel |
| **Manual** | Researcher initiates | Optuna sweep via MLflow | Sequential or Parallel |
| **Nightly** | 02:00 UTC, **no active storms** | Diffusion-only refresh on new latents | Sequential |

```python
from anemoi.training.triggers import evaluate_all, SeasonState
jobs = evaluate_all(now, SeasonState(active_storms=("AL092026",)),
                    drifted_models=("lstm",), new_synoptic_times=600)
```

`evaluate_all` runs every trigger and returns a de-duplicated, dependency-ordered job list.

---

## The cascade

v2's drift trigger said: **"retrain the affected model only."** Applied to any Group 1 model, that is wrong.

Anemoi-Spread's diffusion model and the fusion layer train on latents extracted from specific Group 1 checkpoints. Retrain an LSTM in isolation and you get a new LSTM producing latents in a different representation space, feeding a diffusion model trained to interpret the old one. **Nothing errors.** The ensemble simply becomes worse, in a way that is very hard to attribute.

`expand_jobs()` applies the invalidation automatically:

```python
from anemoi.training.triggers import on_drift
on_drift("lstm")
# [RetrainJob(model='lstm',      reason=DRIFT,   cascaded=False),
#  RetrainJob(model='diffusion', reason=CASCADE, cascaded=True),
#  RetrainJob(model='fusion',    reason=CASCADE, cascaded=True)]
```

Guarantees:

- Group 1 jobs always ordered before derived jobs
- duplicate derived jobs collapsed — an explicitly-requested diffusion retrain is not doubled by the cascade
- retraining a *derived* model cascades no further

```mermaid
flowchart LR
    D[Drift detected<br/>on LSTM] --> J1[Retrain LSTM]
    J1 --> LAT[Regenerate latents]
    LAT --> J2[Retrain diffusion<br/>cascaded]
    LAT --> J3[Retrain fusion<br/>cascaded]
    J2 --> PIN[Re-pin model set]
    J3 --> PIN
```

The registry enforces the same rule from the other direction — see [Model Registry](Model-Registry).

---

## Skew triggers Stage B only

When the [skew audit](Monitoring) alerts, only the fine-tune stage reruns. The pretrained representation is still valid; what has moved is the operational distribution. The job carries `note="Stage B re-fine-tune only (§4.6.3)"` and tag `Trigger.SKEW_DETECTED`.

---

## Nightly latent refresh is suppressed during storms

v2 retrained the diffusion model nightly at 02:00, **unconditionally**.

During an active storm that means consecutive advisories carry forecasts from different models, and any change in ensemble spread between them is uninterpretable — you cannot tell whether uncertainty grew or the generator changed.

```python
nightly_latent(now, SeasonState(active_storms=("AL092026",)))   # []
nightly_latent(now, SeasonState())                               # [diffusion job]
```

While a storm is active the pinned model set holds and the refresh waits.

---

## Drift detection

`monitoring/drift.py` supplies the signal for the drift trigger. Two independent detectors.

### Feature drift

Compares live feature distributions against a **`ReferenceDistribution`** — which must be the Stage B distribution:

```python
ReferenceDistribution.fit(samples, Flavor.ERA5_PRETRAIN)
# DriftError: drift reference must be the Stage B (gdas_finetune) distribution
```

Comparing live GDAS features to ERA5 statistics would show a large constant offset that is not drift at all. It would either fire permanently or be tuned until it never fires.

| Signal | Default threshold | What it usually means |
|---|---|---|
| Standardised mean shift | > 2.0 σ | Model pushed off its training manifold |
| Variance ratio | > 3× or < ⅓ | Upstream feed returning a constant, or a units change |

Minimum 30 live samples before assessing.

### Validation loss

`ValidationLossMonitor` implements the §5.5 rule directly: loss above `baseline × 1.15` for **3 consecutive checks**. A single recovery resets the count.

---

Related: [Training Architecture](Training-Architecture) · [Model Registry](Model-Registry) · [Monitoring](Monitoring)

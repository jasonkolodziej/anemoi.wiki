# Storage and Versioning

Scope v2.1 §9.

---

## Hierarchy

```
storage/
├── raw_data/                    # DVC-tracked, immutable
│   ├── nhc_atcf/
│   ├── era5_reanalysis/
│   ├── gfs_analysis/
│   ├── goes_imagery/
│   └── ndbc_buoy/
├── processed_data/              # DVC-tracked, versioned
│   ├── lstm_datasets/
│   ├── transformer_datasets/
│   ├── gnn_datasets/
│   ├── cnn_datasets/
│   ├── diffusion_datasets/      # latents from Group 1 checkpoints
│   └── pinn_datasets/
├── models/                      # MLflow registry + local backup
│   ├── staging/
│   ├── production/
│   └── archived/
├── checkpoints/                 # ephemeral, 30-day TTL
├── inference_outputs/
│   └── 2026/
│       └── beryl/
│           ├── 20260806_00Z/
│           └── 20260806_06Z/
└── logs/
```

Inference output paths use the canonical cycle label, produced by `time_utils.cycle_label()` and parsed back by `parse_cycle_label()`:

```python
cycle_label(datetime(2026, 8, 6, 6, tzinfo=UTC))   # '20260806_06Z'
```

---

## Backup tiers

| Tier | Location | Retention | Purpose |
|---|---|---|---|
| **Hot** | Local ZFS NAS (SSD pool) | 90 days | Fast training data access, checkpoint recovery |
| **Warm** | Cloudflare R2 | 2 years | Model artifacts, processed datasets, inference outputs |
| **Cold** | AWS Glacier / Backblaze B2 | Permanent | Raw historical data, final model versions |

---

## Retention vs the training plan

v2's retention policy contradicted its own training plan: 1-year GOES retention and 2-year GFS retention against 1980–2025 splits. The v2.1 resolution:

| Product | Raw | Derived |
|---|---|---|
| GOES imagery | Rolling 1 year | **Storm-relative crops retained permanently** |
| Microwave | Rolling 2 years | Storm crops permanent |
| ERA5 | Rolling 10 years | Storm-relative extracts permanent (cold copy) |
| GDAS/GFS | Rolling 2 years hot | 2015–present archived |
| Best-track (both products) | Permanent | — |

Raw imagery retention stays rolling for cost. The storm-relative crops are what training actually consumes, and they are small, so they are kept forever. The CNN training archive therefore grows beyond the rolling window.

---

## MLflow artifact store

| Component | Choice |
|---|---|
| Backend store | PostgreSQL — experiment metadata, params, metrics, tags |
| Artifact store | R2 bucket — model files, checkpoints, plots, datasets |
| Tracking URI | Internal MLflow server with authentication |
| Model registry | Staging → Production → Archived |

The reference implementation's `ModelRegistry` writes a local `registry.json` first and mirrors to MLflow best-effort, so an MLflow outage never fails a training run. See [Model Registry](Model-Registry).

---

## DVC

- Tracks every preprocessing run, feature-engineering script version and raw data snapshot
- Each training run references a DVC commit hash, giving full reproducibility
- MLflow links to DVC via the `dvc_version` tag, validated against `vN.N.N[-suffix]` — see [Experiment Tracking](Experiment-Tracking)

Data rollback is a `dvc checkout` of the previous known-good version, followed by a retrain from that checkpoint. See [Operations Runbook](Operations-Runbook).

---

Related: [Data Pipeline](Data-Pipeline) · [Model Registry](Model-Registry) · [Operations Runbook](Operations-Runbook)

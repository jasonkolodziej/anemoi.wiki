# Branding and Naming

The canonical reference for what things are called and why. If you are adding a model, an experiment, a service, or a colour, this page is the authority — not whatever the nearest existing file happens to do.

Source: **Anemoi Branding Brief v1.2**. Enforced in code by `src/anemoi/branding.py` and `tests/test_branding.py`.

---

## The platform

**Anemoi** — the Greek wind gods. Many winds, one forecast: six models, each reading the storm differently, resolving to a single track with an honest spread around it.

- **Primary domain:** `anemoi.systems`
- **Tagline:** *Many winds. One forecast.*
- **Package / CLI:** `anemoi`

## Product modules

| Module | What it is |
|---|---|
| **Anemoi-Core** | Deterministic engine — the five Group 1 models fused into one track and intensity forecast |
| **Anemoi-Spread** | Probabilistic ensemble generator (Skiron diffusion) — cone, intensity PDF, landfall probability, RI flag |
| **Anemoi-Fusion** | Consensus weighting layer, blending Group 1 by rolling validation skill |
| **Anemoi-API** | Developer interface |
| **Anemoi-Stream** | Real-time data ingestion pipeline |

Hyphenated, both parts capitalised. Not "Anemoi Core", not "anemoi-core" outside code identifiers.

---

## The Anemoi

Each architecture is personified as a wind god. **The god name is the identifier**; the architecture name is an implementation detail that stays in the module name.

| God | Direction | Architecture | Module | Colour | Character |
|---|---|---|---|---|---|
| **Boreas** | N | LSTM / GRU | Core | `#06B6D4` | Fast, violent, first to arrive. The sprinter |
| **Notus** | S | Transformer | Core | `#F59E0B` | Heavy, deliberate, sees the whole sky. The strategist |
| **Eurus** | E | GNN | Core | `#EF4444` | Unpredictable, turbulent, inner-core specialist. The maverick |
| **Zephyrus** | W | CNN / ViT | Core | `#10B981` | Gentle, visual, spring-like. The observer |
| **Kaikias** | NE | PINN / Neural ODE | Core | `#8B5CF6` | Rigid, constrained, unyielding. The disciplinarian |
| **Skiron** | NW | Diffusion | Spread | `#EC4899` | Generative, spreading, mist-like. The oracle |

**Anemoi-Fusion** is a model but not a god — it is the consensus of all six, so it takes the neutral Eye colour `#F8FAFC` rather than a direction.

### Where the god name is used

- MLflow experiment names: `boreas/`, `notus/`, `eurus/`, `zephyrus/`, `kaikias/`, `skiron/`, `fusion/`
- Run tags, model-status badges, API path segments
- Track-line colour in the console — each model's line is its god colour
- Anywhere a human reads which model did something

### Where the architecture name is used

- Module names: `models/lstm.py`, `models/gnn.py`
- Builder functions: `build_lstm()`, `build_diffusion()`
- Technical prose explaining *how* a model works

Do not mix the two in one identifier. There is no `boreas_lstm`.

---

## Resolving between them

`anemoi.branding` is the only place the mapping lives. Never hard-code it a second time.

```python
from anemoi.branding import god, experiment_name, color_for, GODS

god("lstm").name            # 'Boreas'
god("boreas").architecture  # 'lstm'
god("BOREAS").direction     # 'N'   — lookup is case-insensitive
experiment_name("gnn")      # 'eurus'
color_for("diffusion")      # '#EC4899'

[g.name for g in GODS]      # north, south, east, west, then diagonals
```

Unknown names raise `KeyError` rather than falling back to a default. A mistyped experiment name is a run that cannot be found again during a post-mortem, which is exactly what the tagging convention in [Experiment Tracking](Experiment-Tracking) exists to prevent.

---

## Colour rules

The six god colours are **data colours**. If a colour appears on a track line, a status badge, or a run tag, it maps to exactly one model — that is the whole point of the system.

Two further colours exist for the eight-point wind rose, which needs southeast and southwest to close:

| Wind | Direction | Hex | Use |
|---|---|---|---|
| **Euronotus** | SE | `#FB923C` | Structural only — logo glyph, radial layout scaffolding |
| **Lips** | SW | `#A3E635` | Structural only — logo glyph, radial layout scaffolding |

**Never assign these to a model**, a track line, or a run tag. `test_structural_colors_are_never_model_colors` asserts the sets stay disjoint.

At icon sizes below ~48 px, drop the four diagonal petals and render the four cardinals only — Lips sits close enough to Zephyrus emerald to flatten when small.

---

## Adding a seventh model

The rose has two free structural points, but they are structural by rule, not placeholders. If a genuinely new architecture joins:

1. Decide whether it belongs to Core, Spread, or a new module.
2. If it needs a god name, take a classical wind not yet used (Euronotus and Lips are available, but promoting one to a data colour means picking a new structural colour for that petal and updating §5.3 of the brief).
3. Add a `WindGod` record to `GODS` in `branding.py`. The tests covering uniqueness of slugs, architectures and colours will fail if the new entry collides.
4. Add the row to [Model Catalog](Model-Catalog) and the [Glossary](Glossary).

---

## History

Named **AEOLUS / MERIDIAN** through Scope v2.1. Renamed to Anemoi during implementation — see [Decision Log](Decision-Log) for what the old names got wrong and what the rename is enforced by.

---

Related: [Model Catalog](Model-Catalog) · [Glossary](Glossary) · [Experiment Tracking](Experiment-Tracking) · [Decision Log](Decision-Log)

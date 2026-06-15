# Simulation Guide

ASH exposes three executable paths. Each path has a different evidentiary role.

## Script selection

```mermaid
flowchart TD
    A["What do you need?"] --> B{"Visual chart?"}
    B -- "yes" --> C["python simulation.py"]
    B -- "no" --> D{"CSV data?"}
    D -- "yes" --> E["python src/simulate.py"]
    D -- "no" --> F{"Claim controls?"}
    F -- "yes" --> G["python tools/run_simulation_controls.py --quick"]
    F -- "no" --> H["Start with README validation commands"]
```

## Script roles

| Script | Output | Role |
|---|---|---|
| `simulation.py` | `figures/simulation-histogram-generated.png` | Visualization-focused noisy-mixing demo |
| `src/simulate.py` | `data/simulation-results.csv` | Data-focused simulation output |
| `tools/run_simulation_controls.py` | `data/simulation-controls.json` | Control comparisons for Skir documentation |

## Control scenarios

| Scenario | Start | Transform | Noise | Purpose |
|---|---|---|---|---|
| `random_start_ash_noise` | random | ASH transforms | yes | Main noisy ASH comparison |
| `random_start_no_transform_noise` | random | none | yes | Noise-only baseline |
| `random_start_random_transform_noise` | random | random masks | yes | Non-ASH transform baseline |
| `zero_start_ash_no_noise` | zero | ASH transforms | no | Deterministic confinement check |
| `zero_start_ash_noise` | zero | ASH transforms | yes | Noise recovery from atypical start |

## Interpretation boundary

The controls support language about noisy hypercube mixing. They do not prove that ASH codewords uniquely cause an occupancy distribution, and they do not prove physical cosmology.

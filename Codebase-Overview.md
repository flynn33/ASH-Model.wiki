# Codebase Overview

The codebase is a compact Python reference implementation with tests and reproducible evidence generation. Its design favors explicit finite-state operations over implicit behavior.

## Core Module Groups

| Group | Modules | Primary checks |
|---|---|---|
| Finite algebra | `bits.py`, `code.py`, `hypercube.py`, `projection.py`, `adinkra.py` | `test_code.py`, `test_bits_hypercube.py`, `test_projection_adinkra.py` |
| Mapping pipeline | `features.py`, `branching.py`, `reconstruction.py`, `pipeline.py` | `test_features.py`, `test_branching_reconstruction_pipeline.py` |
| Simulation | `simulation.py` | `test_simulation.py` |
| Physics layer | `physics.py`, `empirical.py`, `cosmology.py` | `test_physics.py`, `test_empirical_bridge.py`, `test_cosmology.py` |
| Prediction mechanics | `prediction_ledger.py` | `test_prediction_ledger.py` |
| Background bridge | `background_bridge.py` | `test_background_bridge_remediation.py` |
| Repository gates | tools and docs scripts | repository integrity and claim tests |

## Design Constraints

- State spaces are explicit and finite.
- Integrity coordinate handling is deterministic.
- Decoder claims are bounded to the implemented decoder policy.
- Generated artifacts are checked against manifests.
- Synthetic diagnostics remain labeled as synthetic.
- External validation remains blocked until required data and baseline surfaces exist.

## Tooling

| Tool | Purpose |
|---|---|
| `tools/generate_artifacts.py` | Regenerate deterministic data and figure artifacts |
| `tools/run_proof_suite.py` | Build the proof certificate |
| `tools/verify_repository.py` | Repository consistency gate |
| `tools/check_generated_outputs.py` | Stale-output detector |
| `tools/audit_live_repository_readiness.py` | Readiness gate with science blockers |
| `tools/reproduce_sector_mixing.py` | Sector-mixing reproduction |
| `tools/run_background_bridge_validation.py` | Pass 003 validation output |

## Current Testing Surface

The current merged tree collects 104 tests across 17 files. Counts should be refreshed from `python -m pytest --collect-only -q` whenever publishing a new status summary.

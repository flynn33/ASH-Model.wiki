# ASH Model Wiki

Welcome to the public technical wiki for the Adinkra-Stabilized Hypercube Model (ASH Model). This wiki summarizes the current merged repository state from `main` commit `b6bd95655cbb1bd4d6f8b438cc2107df76deb94c` and reference implementation version `1.1.0`.

ASH is a finite-state reference framework built around a 9-bit hypercube, a parity-explicit doubly-even `[9,4,4]` code, Adinkra quotient structure, deterministic image/video state mapping, exhaustive proof checks, and a conservative finite-observer physics layer. The newest merged work adds sector-mixing resolution pass 002 and background-bridge pass 003 synthetic diagnostics.

## Current Status

| Area | Current repository status | Primary evidence |
|---|---|---|
| Finite ASH mathematics | Verified finite algebra | `proofs/computational-certificate.md`, `tests/test_code.py`, `tests/test_projection_adinkra.py` |
| State mapping pipeline | Deterministic reference implementation | `src/ash_model/`, `config/ash_mapping_v1.json`, `tests/test_features.py` |
| Finite-observer physics | Implemented finite-state stochastic layer | `src/ash_model/physics.py`, `tests/test_physics.py` |
| Sector mixing | Implemented finite payload-sector workbench | `tests/test_sector_mixing.py`, `proofs/sector-mixing-resolution.md` |
| Background bridge | Synthetic recovery and diagnostics only | `src/ash_model/background_bridge.py`, `validation/background_bridge/pass_003/` |
| Prediction ledger | Locking mechanics present; no external prediction locked | `predictions/prediction-ledger.json`, `tests/test_prediction_ledger.py` |
| External cosmology | Open research gate | `docs/ash-cosmology/background-bridge/pass-003/SCIENTIFIC_STATUS.md` |

## Repository Snapshot

| Snapshot item | Value |
|---|---:|
| Tracked files read for this publication | 282 |
| Text files | 271 |
| Binary files | 11 |
| Snapshot bytes | 5,749,491 |
| Test files | 17 |
| Collected test items | 104 |
| Live wiki target | `ASH-Model.wiki` on `master` |

## Orientation Map

```mermaid
flowchart TD
    H["F_2^9 state space"] --> P["Parity-valid 256-state hyperplane"]
    P --> C["Doubly-even rank-4 code"]
    C --> Q["Code orbits and quotient structure"]
    Q --> G["Adinkra and Garden checks"]
    P --> K["Finite-observer pair-flip dynamics"]
    K --> S["Sector-mixing workbench"]
    K --> B["Background bridge diagnostics"]
    B --> O["Open external validation gates"]
```

## First Reading Path

1. Start with [Introduction to ASH Model](Introduction-to-ASH-Model) for the claim boundary.
2. Read [Mathematical Framework](Mathematical-Framework) for the finite algebra.
3. Read [Finite-Observer Physics](Finite-Observer-Physics) for the implemented stochastic layer.
4. Read [ASH Physics Sector Mixing](ASH-Physics-Sector-Mixing) for pass 002.
5. Read [Background Bridge Pass 003](Background-Bridge-Pass-003) for synthetic diagnostics and remaining blockers.
6. Use [Validation and Data Audit](Validation-and-Data-Audit) before citing any result.

## Visual Summary

![Hypercube projection](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/hypercube-3d-projection.png)

![Adinkra graph](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/adinkra-graph-colored.png)

## Verification Quick Start

```bash
python -m pip install -e ".[dev]"
python tools/generate_artifacts.py
python tools/build_manuscript.py
python tools/run_proof_suite.py
python -m pytest
python tools/verify_repository.py
```

## Claim Boundary

The repository verifies the finite ASH algebra, executable mapping semantics, finite-observer stochastic mechanics, sector-mixing workbench, and synthetic background-bridge diagnostics. It does not establish observed spacetime dynamics, measured cosmology, quantum measurement, a unit-bearing bridge to external data, or locked prospective predictions.

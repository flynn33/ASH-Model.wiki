# Getting Started

This page is a practical entry point for running the repository and understanding the wiki. It assumes a local checkout of `flynn33/ASH-Model` on `main`.

## Repository Prerequisites

| Requirement | Purpose |
|---|---|
| Python 3.12 compatible environment | Package execution and tests |
| Editable package install | Imports `ash_model` from the checkout |
| Development dependencies | Test, plotting, and validation tools |
| Git checkout on `main` | Reproduce the current public state |

## Install

```bash
git clone https://github.com/flynn33/ASH-Model.git
cd ASH-Model
python -m pip install -e ".[dev]"
```

## First Verification Pass

Run the core repository checks before interpreting outputs:

```bash
python tools/generate_artifacts.py
python tools/build_manuscript.py
python tools/run_proof_suite.py
python -m pytest
python tools/verify_repository.py
```

For the current merged state, test collection reports 104 test items across 17 test files. The exact count can change as tests are added, so prefer the live `pytest` output over older audit snapshots.

## Minimal Code Example

```python
import numpy as np
from ash_model.pipeline import map_patch

patch = np.linspace(0.0, 1.0, 64).reshape(8, 8)
result = map_patch(patch, branch_depth=4, scale=2, top_k=4)

print(result.source_state)
print([candidate.message for candidate in result.selected])
```

## Reading Order

| Goal | Start with |
|---|---|
| Understand what is proved | [Mathematical Framework](Mathematical-Framework) |
| Understand the finite physics layer | [Finite-Observer Physics](Finite-Observer-Physics) |
| Reproduce evidence files | [Evidence and Artifacts](Evidence-and-Artifacts) |
| Understand synthetic cosmology bridge work | [Background Bridge Pass 003](Background-Bridge-Pass-003) |
| Prepare a change | [Consistency Checklist](Consistency-Checklist) |

## Common Pitfalls

- Do not treat a visual histogram as a cosmology result.
- Do not treat branch scores or reconstruction operators as physical constants.
- Do not treat synthetic background recovery as external-data validation.
- Do not treat an unlocked prediction ledger as a scientific prediction.
- Do not cite stale test counts when the current test suite can be run.

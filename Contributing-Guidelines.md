# Contributing Guidelines

Contributions should be clear, scoped, reproducible, and aligned with the repository's current Skir claim boundary.

## Before opening a pull request

1. Open or link an issue for the change.
2. Work from a focused branch.
3. Keep code, docs, data, and wiki updates in sync.
4. Run the validation commands below.

## Required validation

```bash
python -m pip install numpy matplotlib sympy pytest
python -m compileall .
python -m pytest -q
python tools/audit_claims.py
python tools/run_simulation_controls.py --quick
python tools/verify_branch.py --required-only
python tools/audit_simulation_data.py
```

## Documentation expectations

- Code-theoretic claims must be backed by `src/ash_code.py` and `tests/test_ash_code.py`.
- Simulation claims must be backed by `tools/run_simulation_controls.py` output.
- Wiki pages should be updated when README, docs, scripts, or output paths change.
- License wording should point to the repository `LICENSE` file.

## Pull request checklist

```mermaid
flowchart LR
    A["Issue"] --> B["Focused branch"]
    B --> C["Implementation"]
    C --> D["Docs/wiki update"]
    D --> E["Validation"]
    E --> F["Pull request"]
```

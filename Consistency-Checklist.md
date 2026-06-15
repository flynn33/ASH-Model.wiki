# Consistency Checklist

Use this checklist when updating docs, scripts, data, or wiki pages.

## Accuracy checks

- Commands in wiki pages match `README.md`, `CONTRIBUTING.md`, and executable scripts.
- Output file names match current code behavior:
  - `figures/simulation-histogram-generated.png`
  - `data/simulation-results.csv`
  - `data/simulation-controls.json`
- Skir code claims match `src/ash_code.py` and `tests/test_ash_code.py`.
- Claim language follows `docs/claim-language-policy.md`.
- The README, docs, and wiki agree that simulations are demos and controls, not standalone proof of decoder behavior.
- The license reference points to the repository `LICENSE` file.

## Validation workflow

```mermaid
flowchart LR
    A["Edit docs or code"] --> B["compileall"]
    B --> C["pytest"]
    C --> D["claim audit"]
    D --> E["simulation controls"]
    E --> F["branch verification"]
    F --> G["final gate"]
    G --> H["data audit"]
```

## Review commands

```bash
python -m pip install numpy matplotlib sympy pytest
python -m compileall .
python -m pytest -q
python tools/audit_claims.py
python tools/run_simulation_controls.py --quick
python tools/verify_branch.py --required-only
python tools/audit_simulation_data.py
```

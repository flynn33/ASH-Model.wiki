# Codebase Overview

The repository combines Python code, validation tools, research documentation, LaTeX manuscript sources, data artifacts, and wiki pages.

## Codebase map

```mermaid
flowchart TD
    A["ASH-Model"] --> B["src/"]
    A --> C["tests/"]
    A --> D["tools/"]
    A --> E["docs/"]
    A --> F["latex/"]
    A --> G["data/"]
    A --> H["wiki/"]
    B --> B1["ash_code.py"]
    B --> B2["simulate.py"]
    C --> C1["test_ash_code.py"]
    D --> D1["audit_claims.py"]
    D --> D2["run_simulation_controls.py"]
    D --> D3["verify_branch.py"]
```

## Key paths

| Path | Role |
|---|---|
| `src/ash_code.py` | Skir canonical code and decoder |
| `tests/test_ash_code.py` | Deterministic tests for rank, span, distance, parity, and decoder behavior |
| `tools/audit_claims.py` | Claim-language audit |
| `tools/run_simulation_controls.py` | Reproducible simulation controls |
| `tools/audit_simulation_data.py` | CSV data integrity check |
| `docs/skir-merged-overview.md` | Skir merge overview |
| `docs/canonical-code.md` | Canonical code specification |
| `docs/skir-code-validation.md` | Validation details |
| `docs/falsification-and-controls.md` | Claim boundaries and controls |
| `latex/main.tex` | Publication-oriented manuscript source |
| `wiki/` | Source mirror for GitHub Wiki pages |

## Validation entrypoints

```bash
python -m compileall .
python -m pytest -q
python tools/audit_claims.py
python tools/run_simulation_controls.py --quick
python tools/verify_branch.py --required-only
python tools/audit_simulation_data.py
```

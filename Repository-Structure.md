# Repository Structure

This page maps the current `main` branch after the Skir merge.

## Structure map

```mermaid
flowchart LR
    A["Repository root"] --> B["src/"]
    A --> C["tests/"]
    A --> D["tools/"]
    A --> E["docs/"]
    A --> F["wiki/"]
    A --> G["data/"]
    A --> H["latex/"]
    B --> B1["ash_code.py"]
    B --> B2["simulate.py"]
    C --> C1["test_ash_code.py"]
    D --> D1["audit_claims.py"]
    D --> D2["run_simulation_controls.py"]
    D --> D3["verify_branch.py"]
    E --> E1["canonical-code.md"]
    E --> E2["skir-code-validation.md"]
    E --> E3["falsification-and-controls.md"]
    F --> F1["GitHub Wiki source pages"]
```

## Key paths

| Path | Purpose |
|---|---|
| `README.md` | Main project entrypoint, quick start, Skir summary |
| `changelog/CHANGELOG.md` | Release and documentation change history |
| `src/ash_code.py` | Canonical Skir code layer and decoder |
| `tests/test_ash_code.py` | Code and decoder tests |
| `tools/audit_claims.py` | Claim-alignment audit |
| `tools/run_simulation_controls.py` | Reproducible simulation controls |
| `docs/skir-merged-overview.md` | Merged Skir overview |
| `docs/canonical-code.md` | Canonical code specification |
| `docs/skir-code-validation.md` | Code-theoretic validation details |
| `docs/falsification-and-controls.md` | Supported and unsupported claims |
| `latex/main.tex` | LaTeX manuscript source |
| `wiki/` | Source mirror for GitHub Wiki pages |

# Codebase Overview

The repository is a compact research codebase with paper artifacts, simulation scripts, validation tools, figures, and project governance files.

![Claim discipline map](assets/ash-validation-map.svg)

## Repository map

```mermaid
flowchart TD
    R["Repository root"] --> PY["Python scripts"]
    R --> DOCS["Research docs"]
    R --> LATEX["LaTeX manuscript"]
    R --> DATA["Data and figures"]
    R --> GOV["Governance and CI"]

    PY --> P1["simulation.py"]
    PY --> P2["src/simulate.py"]
    PY --> P3["src/derive-9-properties.py"]
    PY --> P4["tools/audit_simulation_data.py"]

    DOCS --> D1["docs/ASH-research-paper.md"]
    DOCS --> D2["docs/*validation*.md"]
    DOCS --> D3["docs/*audit*.md"]

    LATEX --> L1["latex/main.tex"]
    LATEX --> L2["latex/references.bib"]

    DATA --> F1["figures/*.png"]
    DATA --> F2["data/simulation-results.csv"]

    GOV --> G1["CONTRIBUTING.md"]
    GOV --> G2[".github/workflows/*.yml"]
```

## Main executable files

| Path | Role |
|---|---|
| `simulation.py` | Visualization-focused agent simulation that renders a histogram |
| `src/simulate.py` | Data-focused simulation that writes `data/simulation-results.csv` |
| `src/derive-9-properties.py` | Checks mathematical properties used to motivate 9 dimensions |
| `tools/audit_simulation_data.py` | Validates CSV structure and simulation-data consistency |
| `scripts/github/discussion_agent.py` | Routes discussion posts to repository-grounded response logic |
| `scripts/github/discussion_topic_agent.py` | Seeds repository-derived discussion topics |
| `scripts/github/discussion_moderation_agent.py` | Moderates discussions according to repository policy |

## Documentation files

| Path | Role |
|---|---|
| `README.md` | Public entry point, quick start, repository contents, citation, license summary |
| `CONTRIBUTING.md` | Contribution requirements and pull request expectations |
| `CODE_OF_CONDUCT.md` | Conduct expectations for collaboration and discussions |
| `docs/ASH-research-paper.md` | Markdown research-paper narrative |
| `latex/main.tex` | Publication-oriented LaTeX manuscript |
| `axioms-of-existence.json` | Structured axiom definitions |
| `changelog/CHANGELOG.md` | Versioned change record |

## Figure files

| Path | Description |
|---|---|
| `figures/hypercube-3d-projection.png` | Lower-dimensional projection of hypercube structure |
| `figures/adinkra-graph-colored.png` | Colored adinkra graph visual |
| `figures/single-bit-error.png` | Single-bit error illustration |
| `figures/simulation-histogram.png` | Simulation occupancy distribution |

## Dependency surface

```mermaid
flowchart LR
    N["numpy"] --> S1["simulation.py"]
    N --> S2["src/simulate.py"]
    M["matplotlib"] --> S1
    SY["sympy"] --> S3["src/derive-9-properties.py"]
    PY["Python stdlib"] --> A["tools and GitHub scripts"]
```

## Development flow

```mermaid
flowchart TD
    A["Change code or docs"] --> B["Run local validation"]
    B --> C["Update README/docs if behavior changed"]
    C --> D["Open issue-linked pull request"]
    D --> E["CI checks"]
    E --> F["Review"]
    F --> G["Merge"]
```

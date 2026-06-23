# Repository Structure

This page maps repository paths to their purpose.

## Top-level paths

| Path | Purpose |
|---|---|
| `README.md` | Main project overview and quick start |
| `CONTRIBUTING.md` | Required contribution process |
| `CODE_OF_CONDUCT.md` | Collaboration and discussion conduct |
| `LICENSE` | Custom restrictive license |
| `VERSION` | Current project version |
| `axioms-of-existence.json` | Structured axiom definitions |
| `simulation.py` | Visualization simulation entry point |
| `src/` | Supporting Python scripts |
| `tools/` | Validation and audit tools |
| `docs/` | Research, audit, and governance documentation |
| `latex/` | LaTeX paper source and bibliography |
| `data/` | Simulation CSV output |
| `figures/` | Project images and generated visualizations |
| `wiki/` | Repository-side wiki source mirror |
| `.github/` | Workflows, templates, and automation config |

## Tree overview

```text
ASH-Model/
  README.md
  CONTRIBUTING.md
  CODE_OF_CONDUCT.md
  LICENSE
  VERSION
  axioms-of-existence.json
  simulation.py
  src/
    derive-9-properties.py
    simulate.py
  tools/
    audit_simulation_data.py
  docs/
    ASH-research-paper.md
    data-accuracy-audit.md
    python-code-validation.md
    consistency-validation-report.md
    mathematical-accuracy-review.md
    repository-review.md
    governance/
  latex/
    main.tex
    references.bib
    bibtex.bib
  data/
    simulation-results.csv
  figures/
    adinkra-graph-colored.png
    hypercube-3d-projection.png
    simulation-histogram.png
    single-bit-error.png
```

## Automation files

| Path | Purpose |
|---|---|
| `.github/workflows/ci.yml` | Python syntax, JSON, compile, discussion config, and data audit checks |
| `.github/workflows/readme-drift-check.yml` | Warns when README content drifts from repository structure |
| `.github/workflows/changelog-validation.yml` | Validates changelog entry shape |
| `.github/workflows/version-tracking.yml` | Checks PR classification against version impact |
| `.github/workflows/version-assignment.yml` | Bumps version after qualifying changelog updates on `main` |
| `.github/workflows/wiki-sync.yml` | Updates repository-side `wiki/` pages from canonical files |
| `.github/workflows/discussion-agents.yml` | Routes new discussions to repository-grounded responses |
| `.github/workflows/discussion-topic-seeder.yml` | Seeds discussion topics from repository content |
| `.github/workflows/discussion-moderation.yml` | Enforces discussion moderation policy |
| `.github/workflows/ai-contributor-check.yml` | Checks pull requests for disallowed attribution metadata |
| `.github/workflows/copilot-review.yml` | Requests configured pull request review automation |

## Source-to-output relationships

```mermaid
flowchart LR
    A["simulation.py"] --> B["figures/simulation-histogram-generated.png"]
    C["src/simulate.py"] --> D["data/simulation-results.csv"]
    E["tools/audit_simulation_data.py"] --> D
    F["latex/main.tex"] --> G["Compiled PDF"]
    H["axioms-of-existence.json"] --> I["Axioms documentation"]
```

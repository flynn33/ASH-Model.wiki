# Getting Started

This page gets a local ASH Model checkout running from a fresh clone.

## Prerequisites

| Requirement | Purpose |
|---|---|
| Python 3.10 or newer | Runs simulation, validation, and discussion tooling |
| `numpy` | Binary-state simulation and array operations |
| `matplotlib` | Histogram rendering in `simulation.py` |
| `sympy` | Number-theoretic derivations in `src/derive-9-properties.py` |
| A TeX distribution | Optional, for compiling `latex/main.tex` |

## Clone the repository

```bash
git clone https://github.com/flynn33/ASH-Model.git
cd ASH-Model
```

## Install Python dependencies

The repository currently documents direct package installation rather than a dependency manifest:

```bash
python -m pip install numpy matplotlib sympy
```

## First validation pass

Use this sequence before changing code or documentation:

```bash
python -m py_compile simulation.py src/simulate.py src/derive-9-properties.py tools/audit_simulation_data.py scripts/github/discussion_agent.py scripts/github/discussion_topic_agent.py scripts/github/discussion_moderation_agent.py
python -m json.tool axioms-of-existence.json > /dev/null
python -m compileall -q simulation.py src tools scripts
python scripts/github/discussion_agent.py --validate-config --root .
python scripts/github/discussion_topic_agent.py --validate-config --root .
python scripts/github/discussion_moderation_agent.py --validate-config --root .
python tools/audit_simulation_data.py
```

## Run the model

```mermaid
flowchart LR
    A["Choose a goal"] --> B{"Need a figure?"}
    B -- "yes" --> C["python simulation.py"]
    B -- "no" --> D{"Need CSV data?"}
    D -- "yes" --> E["python src/simulate.py"]
    D -- "no" --> F{"Need mathematical checks?"}
    F -- "yes" --> G["python src/derive-9-properties.py"]
    F -- "no" --> H["Read docs/ASH-research-paper.md"]
```

### Visualization path

```bash
python simulation.py
```

Output:

- prints final occupancy counts per Hamming-weight plane
- saves `figures/simulation-histogram-generated.png`

### Data path

```bash
python src/simulate.py
```

Output:

- prints L-system branch checkpoints
- prints realm distribution by Hamming weight
- writes `data/simulation-results.csv`

### Number-theory derivation path

```bash
python src/derive-9-properties.py
```

Output:

- divisor count for 9
- refactorability checks
- digital-root checks for multiples of 9
- critical-dimension calculation yielding 9 spatial dimensions

## Compile the paper

From the repository root:

```bash
cd latex
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

The active bibliography file is `latex/references.bib`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: numpy` | Dependencies not installed | Run `python -m pip install numpy matplotlib sympy` |
| `matplotlib` window blocks execution | Local plotting backend behavior | Close the plot window after `simulation.py` renders |
| CSV audit fails | `data/simulation-results.csv` is missing or stale | Run `python src/simulate.py`, then rerun `python tools/audit_simulation_data.py` |
| LaTeX bibliography missing | `bibtex main` was skipped | Run the full four-command LaTeX sequence |

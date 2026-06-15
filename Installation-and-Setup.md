# Installation and Setup

## Requirements

- Python 3.10 or newer for local development.
- A TeX distribution if compiling `latex/main.tex`.
- Python packages: `numpy`, `matplotlib`, `sympy`, `pytest`.

## Clone

```bash
git clone https://github.com/flynn33/ASH-Model.git
cd ASH-Model
```

## Install Python packages

```bash
python -m pip install numpy matplotlib sympy pytest
```

The repository does not currently require a `requirements.txt` file for the documented validation path.

## Validate

```bash
python -m compileall .
python -m pytest -q
python tools/audit_claims.py
python tools/run_simulation_controls.py --quick
python tools/verify_branch.py --required-only
python tools/audit_simulation_data.py
```

## Run simulations

```bash
python simulation.py
python src/simulate.py
python tools/run_simulation_controls.py --quick
```

## Compile the manuscript

```bash
cd latex
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Setup flow

```mermaid
flowchart LR
    A["Clone repository"] --> B["Install packages"]
    B --> C["Run validation"]
    C --> D["Run simulations"]
    D --> E["Compile manuscript if needed"]
```

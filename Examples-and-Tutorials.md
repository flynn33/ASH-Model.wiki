# Examples and Tutorials

This page gives practical workflows for reading, running, and validating the ASH Model repository.

## Tutorial 1: Read the model from top to bottom

Use this order for a conceptual pass:

```mermaid
flowchart TD
    A["README.md"] --> B["docs/ASH-research-paper.md"]
    B --> C["axioms-of-existence.json"]
    C --> D["Mathematical Framework wiki page"]
    D --> E["Simulation Guide wiki page"]
    E --> F["Validation and Data Audit wiki page"]
```

Expected outcome:

- you understand the 9D hypercube state space;
- you can explain Hamming-weight planes;
- you know what each simulation script does;
- you know which claims are executable and which are theoretical.

## Tutorial 2: Generate a simulation figure

```bash
python -m pip install numpy matplotlib sympy
python simulation.py
```

Expected output:

- terminal summary of occupancy by plane;
- generated figure at `figures/simulation-histogram-generated.png`.

The script uses:

```text
DIM = 9
NUM_AGENTS = 2000
TICKS = 2000
NOISE_PROB = 0.01
```

## Tutorial 3: Regenerate CSV data

```bash
python src/simulate.py
```

Expected output:

- branch count checkpoints at tick 0, 100, 200, and so on;
- realm distribution by Hamming weight;
- `data/simulation-results.csv`.

Then validate:

```bash
python tools/audit_simulation_data.py
```

## Tutorial 4: Verify mathematical properties of 9

```bash
python src/derive-9-properties.py
```

The script prints:

- `tau(9)`;
- odd-number refactorability checks;
- smallest odd composite result;
- adjusted digital roots for multiples of 9;
- critical-dimension calculation and spatial dimension count.

## Tutorial 5: Validate discussion automation configuration

```bash
python scripts/github/discussion_agent.py --validate-config --root .
python scripts/github/discussion_topic_agent.py --validate-config --root .
python scripts/github/discussion_moderation_agent.py --validate-config --root .
```

Expected outcome:

- each command exits successfully;
- configuration files are parseable;
- repository-grounded routing and moderation settings are valid.

## Tutorial 6: Compile the manuscript

```bash
cd latex
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Expected outcome:

- a compiled PDF from `latex/main.tex`;
- bibliography resolved from `latex/references.bib`.

## Tutorial 7: Review a proposed change

Use this checklist:

| Step | Command or check |
|---|---|
| Python syntax | `python -m py_compile simulation.py src/simulate.py src/derive-9-properties.py tools/audit_simulation_data.py` |
| JSON validity | `python -m json.tool axioms-of-existence.json > /dev/null` |
| Bytecode compile | `python -m compileall -q simulation.py src tools scripts` |
| Data audit | `python tools/audit_simulation_data.py` |
| Documentation | Confirm README, wiki, and docs agree with changed behavior |

## Common mistakes

| Mistake | Correction |
|---|---|
| Running `src/simulate.py` and expecting a plot | Use `simulation.py` for the plotted histogram |
| Running `simulation.py` and expecting CSV | Use `src/simulate.py` for `data/simulation-results.csv` |
| Assuming exact same random output every run | Add a seed if exact reproducibility is needed |
| Treating wiki diagrams as proof | Use validation commands and reports for evidence |

# ASH Model Wiki

Welcome to the working wiki for the Adinkra-Stabilized Hypercube Model, or ASH Model.

The ASH Model is a theoretical and computational framework for exploring a 9-dimensional binary hypercube as a procedural cosmology. It combines hypercube geometry, adinkra-inspired transformations, doubly-even codeword constraints, simulation data, and modal-logic axioms into one reproducible research surface.

This wiki is organized for three audiences:

| Audience | Start here | Goal |
|---|---|---|
| New readers | [[Introduction to ASH Model|Introduction-to-ASH-Model]] | Understand the model, vocabulary, and conceptual layers |
| Developers | [[Getting Started|Getting-Started]] | Clone, install dependencies, run checks, and reproduce outputs |
| Reviewers | [[Validation and Data Audit|Validation-and-Data-Audit]] | Verify scripts, data files, and mathematical claims |

## Model at a glance

```mermaid
flowchart TD
    A["ASH Model"] --> B["9D binary hypercube"]
    A --> C["Adinkra-inspired transformations"]
    A --> D["Doubly-even codewords"]
    A --> E["Agent simulations"]
    A --> F["Axioms of existence"]

    B --> B1["512 binary states"]
    B --> B2["10 Hamming-weight planes"]
    C --> C1["XOR transformations"]
    D --> D1["Weights divisible by 4"]
    E --> E1["Occupancy distributions"]
    E --> E2["CSV and figure outputs"]
    F --> F1["Relational ontology"]
    F --> F2["Persistence and self-reference"]
```

## What the repository contains

| Area | Primary files | Description |
|---|---|---|
| Paper and theory | `docs/ASH-research-paper.md`, `latex/main.tex`, `axioms-of-existence.json` | Research narrative, formal manuscript, and foundational axioms |
| Simulation code | `simulation.py`, `src/simulate.py`, `src/derive-9-properties.py` | Visual simulation, CSV-producing simulation, and number-theoretic derivations |
| Validation | `tools/audit_simulation_data.py`, `docs/*validation*.md`, `docs/*audit*.md` | Reproducibility and consistency checks |
| Figures | `figures/*.png` | Hypercube, adinkra, bit-error, and simulation-output visuals |
| Contribution workflow | `CONTRIBUTING.md`, `.github/workflows/*.yml` | Pull request requirements, CI, discussion automation, and governance |

## Visual entry points

![Hypercube projection](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/hypercube-3d-projection.png)

![Adinkra graph](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/adinkra-graph-colored.png)

![Simulation histogram](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/simulation-histogram.png)

## Essential pages

| Page | Use it for |
|---|---|
| [[Getting Started|Getting-Started]] | Repository setup, dependencies, and first commands |
| [[Introduction to ASH Model|Introduction-to-ASH-Model]] | Conceptual overview and terminology |
| [[Mathematical Framework|Mathematical-Framework]] | Hypercube, Hamming weights, XOR transforms, codeword constraints |
| [[Hypercube and Adinkra Visual Guide|Hypercube-and-Adinkra-Visual-Guide]] | Visual explanation of the state space and transformation layer |
| [[Axioms of Existence|Axioms-of-Existence]] | Five axioms encoded in `axioms-of-existence.json` |
| [[Research Paper Guide|Research-Paper-Guide]] | How to read and compile the manuscript |
| [[Simulation Guide|Simulation-Guide]] | How the two simulation scripts differ and when to use each |
| [[Validation and Data Audit|Validation-and-Data-Audit]] | Commands and interpretation for repository verification |
| [[Codebase Overview|Codebase-Overview]] | File-by-file map of the code and docs |
| [[Examples and Tutorials|Examples-and-Tutorials]] | Worked commands and reading paths |
| [[Theoretical Applications|Theoretical-Applications]] | Research directions and limits |
| [[Governance and Discussions|Governance-and-Discussions]] | Discussion automation, moderation, and project process |
| [[License and Use|License-and-Use]] | Custom license terms and citation requirements |

## Current claim boundary

The wiki uses precise language:

- The repository implements exploratory simulations over a 9-dimensional binary state space.
- The simulations produce Gaussian-like occupancy distributions over Hamming-weight planes.
- The code uses adinkra-inspired XOR transformations and doubly-even codeword examples.
- The repository does not claim empirical validation of physical cosmology.
- The research paper and validation reports should be read together: one explains the model, the other checks repository consistency.

## Reproducible quick check

Run these commands from the repository root:

```bash
python -m pip install numpy matplotlib sympy
python -m py_compile simulation.py src/simulate.py src/derive-9-properties.py tools/audit_simulation_data.py scripts/github/discussion_agent.py scripts/github/discussion_topic_agent.py scripts/github/discussion_moderation_agent.py
python -m json.tool axioms-of-existence.json > /dev/null
python -m compileall -q simulation.py src tools scripts
python tools/audit_simulation_data.py
```

Expected result: syntax checks pass, JSON validation passes, bytecode compilation passes, and the data audit reports `RESULT: PASS`.

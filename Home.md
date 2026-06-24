# ASH Model Wiki

The Adinkra-Stabilized Hypercube Model, or ASH Model, is a layered cosmological framework built on a finite 9-dimensional binary state space. Its central move is elegant: treat `F2^9` as a complete realm substrate, use adinkra-inspired code transformations as a stabilizing symmetry layer, observe the resulting simulation behavior, and interpret persistence through five formal axioms of existence.

![ASH Model layered cosmological synthesis](assets/ash-cosmology-synthesis.svg)

The diagram above is the wiki's primary reading map. It shows the model as a synthesis rather than a single simulation:

1. `F2^9` supplies a finite 512-state universe substrate.
2. Adinkra-inspired masks and doubly-even codeword constraints supply structured transformations.
3. Agent simulations expose Hamming-weight occupancy behavior and branching analogies.
4. Five axioms define the interpretive ontology: relation, compressibility, persistence, erasure cost, and self-reference.
5. The result is a theoretical and computational cosmology model, not an empirical proof of physical cosmology.

For narrow screens, the same structure is summarized as a vertical stack:

![Mobile ASH model stack](assets/ash-mobile-model-stack.svg)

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
| [[Visual Model Atlas|Visual-Model-Atlas]] | The full explanatory visual system in one place |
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

This wiki aims to present the model at its proper level of ambition without overstating the evidence:

- The repository implements exploratory simulations over a 9-dimensional binary state space.
- The simulations produce Gaussian-like occupancy distributions over Hamming-weight planes.
- The code uses adinkra-inspired XOR transformations and doubly-even codeword examples.
- The repository does not claim empirical validation of physical cosmology.
- The research paper and validation reports should be read together: one explains the model, the other checks repository consistency.

![Claim discipline map](assets/ash-validation-map.svg)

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

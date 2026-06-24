# Introduction to ASH Model

The Adinkra-Stabilized Hypercube Model is an exploratory cosmological framework that treats a 9-dimensional binary hypercube as a structured realm space. The model is not merely "a simulation in nine dimensions." It is a layered construction that connects several mathematical and physical languages into one finite, executable surface.

At the computational level, the model is concrete:

- a state is a length-9 binary vector;
- the full state space contains `2^9 = 512` vertices;
- Hamming weight partitions those vertices into 10 planes, from weight 0 through weight 9;
- transformations are represented with XOR operations;
- simulations track how agent populations move across the Hamming-weight planes.

At the interpretive level, the model connects those mechanics to adinkra-inspired symmetry, error-correcting code language, L-system branching, string-theory dimensional context, and modal-logic axioms of existence.

![ASH layered synthesis](assets/ash-cosmology-synthesis.svg)

## Layered model

```mermaid
flowchart TB
    A["Interpretive layer"] --> A1["Procedural cosmology"]
    A --> A2["Many-worlds style branching analogy"]
    A --> A3["Persistence and consciousness axioms"]

    B["Mathematical layer"] --> B1["F_2^9 binary state space"]
    B --> B2["Hamming-weight planes"]
    B --> B3["Doubly-even codeword examples"]
    B --> B4["Averaging over XOR transformations"]

    C["Computational layer"] --> C1["simulation.py"]
    C --> C2["src/simulate.py"]
    C --> C3["data/simulation-results.csv"]
    C --> C4["tools/audit_simulation_data.py"]

    A --> B
    B --> C
```

This layered structure matters because each layer answers a different question:

| Layer | Question it answers |
|---|---|
| Hypercube geometry | What is the finite state space? |
| Code and symmetry | What transformations preserve intended structure? |
| Simulation dynamics | What behavior appears when agents move through the space? |
| Axiom foundation | What makes a pattern count as persistent or existent? |
| Cosmological interpretation | How can these layers be read as a procedural cosmology? |

## Core vocabulary

| Term | Meaning in this repository |
|---|---|
| Binary state | A vector of nine bits, for example `[1,0,1,0,0,1,0,1,0]` |
| 9D hypercube | The graph of all 512 binary states connected by single-bit flips |
| Hamming weight | The number of 1s in a binary state |
| Hamming-weight plane | All states with the same Hamming weight |
| XOR transform | A bitwise addition modulo 2 operation, written as `x xor c` |
| Codeword | A binary vector used as a transformation mask |
| Doubly-even | A codeword whose Hamming weight is divisible by 4 |
| Adinkra-inspired | Borrowing graph and transformation language from adinkra representations |
| L-system branching | A symbolic branching process used as a decoherence-style analogy |

## Why nine dimensions?

The repository motivates 9 using several independent lenses:

| Lens | Repository surface |
|---|---|
| Hypercube tractability | `2^9 = 512` states is large enough for structure and small enough to simulate directly |
| Hamming geometry | 10 weight planes produce a natural middle around 4.5 |
| Number theory | `src/derive-9-properties.py` checks refactorability and digital-root properties |
| String-theory context | The derivation script records the 10D critical-dimension calculation as 9 spatial dimensions |
| Coding-theory framing | Doubly-even codewords preserve the intended transformation constraint |

## Claim boundary

The wiki distinguishes implementation from interpretation:

| Claim type | Status |
|---|---|
| The repository implements 9D binary simulations | Directly implemented |
| The code saves a CSV and figure outputs | Directly implemented |
| Hamming-weight distributions are Gaussian-like in validation snapshots | Supported by validation reports and data audit |
| The axioms provide a modal-logic interpretive foundation | Encoded in `axioms-of-existence.json` |
| The model is an empirically validated physical cosmology | Not established by the repository |

![Claim discipline map](assets/ash-validation-map.svg)

## Read next

- [[Mathematical Framework|Mathematical-Framework]] for formal state-space definitions
- [[Simulation Guide|Simulation-Guide]] for executable behavior
- [[Axioms of Existence|Axioms-of-Existence]] for the foundational axiom layer
- [[Validation and Data Audit|Validation-and-Data-Audit]] for verification commands and expected outputs

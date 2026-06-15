# Introduction to ASH Model

ASH is a research and simulation framework for exploring high-dimensional binary state spaces, code-theoretic stabilizers, and procedural-cosmology style models.

The current repository baseline is the merged Skir formulation. Skir separates the raw state space from the canonical code layer and narrows claims to what the code and tests support.

## Three-layer view

```mermaid
flowchart LR
    A["F2^9 raw state space"] --> B["Skir canonical code C"]
    B --> C["Decoder and validation tests"]
    A --> D["Simulation demos"]
    D --> E["Control comparisons"]
    C --> F["Supported code-theoretic claims"]
    E --> G["Conservative noisy-mixing language"]
```

## Raw state space

The repository uses the 9-bit binary state space:

```text
F2^9 = {0,1}^9
|F2^9| = 512
```

Scripts may operate over this full state space. The canonical Skir code is a smaller subset used for code-theoretic structure and decoder tests.

## Canonical code

The canonical code is:

```text
C = span_F2({g1, g2, g3, g4})
|C| = 16
d_min(C) = 4
```

Coordinate 9 is the parity/integrity coordinate for canonical codewords:

```text
c9 = c1 xor c2 xor c3 xor c4 xor c5 xor c6 xor c7 xor c8
```

## What ASH currently provides

- A testable code layer in `src/ash_code.py`.
- Deterministic validation in `tests/test_ash_code.py`.
- Visualization and data scripts for hypercube mixing.
- Controls that compare ASH transforms with no-transform and random-transform baselines.
- Documentation gates that prevent unsupported self-dual, Hamming-bound simulation, and overbroad validation claims.

## What remains exploratory

ASH remains an exploratory, classical, discrete framework. The repository does not establish empirical physical validation and does not claim that simulation outputs independently prove decoder correction.

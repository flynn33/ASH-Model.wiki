# Theoretical Applications

ASH is an exploratory framework. The Skir merge makes the current code-theoretic layer precise while keeping broader applications clearly separated from validated repository behavior.

## Application map

```mermaid
flowchart TD
    A["Skir code layer"] --> B["Coding theory"]
    A --> C["Hypercube dynamics"]
    A --> D["Procedural generation"]
    A --> E["Research scaffolding"]
    B --> B1["Rank, distance, parity"]
    C --> C1["Hamming-weight occupancy"]
    D --> D1["Discrete state transitions"]
    E --> E1["Formal hypotheses for future work"]
```

## Coding theory

The strongest validated surface is the canonical `[9,4,4]` code:

- rank 4;
- 16 codewords;
- minimum distance 4;
- doubly-even weight distribution;
- coordinate 9 parity/integrity;
- explicit single-bit decoder correction.

## Simulation theory

The scripts provide a controlled way to compare transform choices and noisy hypercube mixing. They are useful for exploratory analysis, but they do not establish empirical physical validation.

## Procedural generation

ASH can be used as a discrete scaffold for procedural state transitions, especially where binary vectors, parity coordinates, and controlled transform families are useful.

## Research scaffolding

Broader links to supersymmetry-inspired graphs, coding theory, high-dimensional geometry, and procedural cosmology remain research directions. New claims should be added only when paired with code, tests, and documentation updates.

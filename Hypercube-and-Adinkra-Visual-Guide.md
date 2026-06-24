# Hypercube and Adinkra Visual Guide

This page explains the visual language used by the ASH Model.

![Hamming shell structure](assets/ash-hamming-shells.svg)

## 9D hypercube intuition

A 9D binary hypercube can be understood as a graph:

- each vertex is a 9-bit state;
- each edge connects states that differ by one bit;
- each Hamming-weight plane groups states by how many bits are set to 1.

```mermaid
flowchart TD
    A["Binary state x"] --> B["9 coordinates"]
    B --> C["Single-bit flips"]
    C --> D["Hypercube edges"]
    B --> E["Hamming weight"]
    E --> F["Plane 0 through plane 9"]
```

![Hypercube projection](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/hypercube-3d-projection.png)

The image is a lower-dimensional projection. It is not a literal drawing of all 512 vertices, but it gives a visual handle for hypercube connectivity.

## Hamming-weight shells

The model often talks about movement across Hamming-weight planes rather than about individual vertices.

```mermaid
flowchart LR
    W0["0 ones"] --- W1["1 one"] --- W2["2 ones"] --- W3["3 ones"] --- W4["4 ones"] --- W5["5 ones"] --- W6["6 ones"] --- W7["7 ones"] --- W8["8 ones"] --- W9["9 ones"]
```

The middle planes contain the most states. This is why random binary states naturally concentrate around weights 4 and 5.

## Adinkra-inspired transformation layer

Adinkras are used as a visual and algebraic inspiration for structured transformations. In this repository, the executable operation is XOR with selected binary masks.

```mermaid
flowchart LR
    X["Agent state x"] --> OP["xor codeword c"]
    C["Doubly-even mask c"] --> OP
    OP --> Y["Transformed state y"]
    Y --> W["New Hamming weight"]
```

![Adinkra graph](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/adinkra-graph-colored.png)

The graph image is a conceptual visual aid for colored transformation structure. In the executable scripts, this visual language is represented by binary masks and XOR transformations rather than a full supersymmetry implementation.

![Transformation and evidence pipeline](assets/ash-transform-evidence.svg)

## Single-bit error visual

![Single-bit error](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/single-bit-error.png)

The model uses bit-flip noise in `simulation.py`:

```python
if np.random.rand() < NOISE_PROB:
    flip_bit = np.random.randint(DIM)
    agents[i, flip_bit] ^= 1
```

This is a stochastic single-coordinate perturbation. It is useful for studying resilience of the simulated occupancy distribution.

## Visual pipeline

```mermaid
flowchart TD
    A["Initialize random agents"] --> B["Choose codeword"]
    B --> C["Apply XOR transform"]
    C --> D["Optionally flip one random bit"]
    D --> E["Compute Hamming weights"]
    E --> F["Count occupancy by plane"]
    F --> G["Render histogram"]
```

## Output figure

![Simulation histogram](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/simulation-histogram.png)

The histogram summarizes how many agents occupy each Hamming-weight plane after a simulation run.

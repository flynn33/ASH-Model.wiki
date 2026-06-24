# Mathematical Framework

This page describes the mathematical surface implemented and documented by the repository.

![Hamming shell structure](assets/ash-hamming-shells.svg)

## State space

The model uses the 9-dimensional binary vector space:

```text
F_2^9 = {0,1}^9
```

Each state has nine coordinates:

```text
x = (x1, x2, x3, x4, x5, x6, x7, x8, x9)
```

The full state space contains:

```text
|F_2^9| = 2^9 = 512 states
```

## Hamming-weight planes

The Hamming weight of a state is the number of 1s in the vector:

```text
wt(x) = x1 + x2 + ... + x9
```

There are 10 possible weights, from 0 through 9.

```mermaid
flowchart LR
    P0["Plane 0\n1 state"] --> P1["Plane 1\n9 states"]
    P1 --> P2["Plane 2\n36 states"]
    P2 --> P3["Plane 3\n84 states"]
    P3 --> P4["Plane 4\n126 states"]
    P4 --> P5["Plane 5\n126 states"]
    P5 --> P6["Plane 6\n84 states"]
    P6 --> P7["Plane 7\n36 states"]
    P7 --> P8["Plane 8\n9 states"]
    P8 --> P9["Plane 9\n1 state"]
```

The plane sizes follow binomial coefficients:

| Weight | Number of states | Formula |
|---:|---:|---|
| 0 | 1 | C(9,0) |
| 1 | 9 | C(9,1) |
| 2 | 36 | C(9,2) |
| 3 | 84 | C(9,3) |
| 4 | 126 | C(9,4) |
| 5 | 126 | C(9,5) |
| 6 | 84 | C(9,6) |
| 7 | 36 | C(9,7) |
| 8 | 9 | C(9,8) |
| 9 | 1 | C(9,9) |

This binomial structure is not a decorative detail. It explains why the middle planes are the natural gravitational center of the model's occupancy visuals. A random population over `F2^9` already has a strong combinatorial reason to concentrate near weights 4 and 5, so simulation claims should always be read against that baseline.

## XOR transformations

Simulation transformations use XOR, implemented in NumPy as addition modulo 2:

```python
agents = (agents + code) % 2
```

Mathematically:

```text
x -> x xor c
```

where `x` is an agent state and `c` is a codeword.

![Transformation and evidence pipeline](assets/ash-transform-evidence.svg)

## Codeword constraint

The visualization script uses six adinkra-inspired codewords:

| Codeword | Weight | Doubly-even? |
|---|---:|---|
| `[1,1,1,1,0,0,0,0,0]` | 4 | yes |
| `[1,1,0,0,1,1,0,0,0]` | 4 | yes |
| `[1,0,1,0,1,0,1,0,0]` | 4 | yes |
| `[1,0,0,1,1,0,0,1,0]` | 4 | yes |
| `[1,1,1,1,1,1,1,1,0]` | 8 | yes |
| `[0,0,0,0,1,1,1,1,0]` | 4 | yes |

A codeword is doubly-even when:

```text
wt(c) = 0 mod 4
```

## Averaging operator

The research paper defines an averaging operator over a code `C`:

```text
T f(x) = (1 / |C|) * sum over c in C of f(x xor c)
```

Intuition:

```mermaid
flowchart TD
    A["Function f on the hypercube"] --> B["Choose codeword c in C"]
    B --> C["Translate x to x xor c"]
    C --> D["Evaluate f(x xor c)"]
    D --> E["Average over all c"]
    E --> F["C-invariant view of f"]
```

The simulation approximates this kind of transformation averaging by repeatedly selecting codewords and applying XOR transforms to agents.

## Error-correction framing

The repository uses the standard coding-theory inequality:

```text
2t < d
```

where:

| Symbol | Meaning |
|---|---|
| `t` | number of errors to correct |
| `d` | minimum distance of the code |

The wiki keeps this as a mathematical framing. It does not claim that every simulation path is a complete decoder implementation.

## Number-theoretic derivation for 9

`src/derive-9-properties.py` checks:

| Property | Repository result |
|---|---|
| Divisor count | `tau(9) = 3` |
| Refactorability | `9 % 3 == 0` |
| Smallest odd composite | `9 = 3^2` |
| Digital roots | Multiples of 9 return adjusted digital root 9 |
| Critical dimension | 10 total dimensions imply 9 spatial dimensions in the recorded calculation |

# Mathematical Framework

This page summarizes the current mathematical surface of ASH after the Skir merge.

## Hypercube layer

The raw state space is the 9-dimensional binary hypercube:

```text
H9 = ({0,1}^9, E)
```

Vertices are 9-bit vectors. Hamming-weight planes partition the state space by:

```text
wt(x) = x1 + x2 + ... + x9
```

## Skir code layer

The canonical code `C` is generated over GF(2) by:

```text
g1 = 1 1 1 1 0 0 0 0 0
g2 = 1 1 0 0 1 1 0 0 0
g3 = 1 0 1 0 1 0 1 0 0
g4 = 1 0 0 1 1 0 0 0 1
```

```text
C = span_F2({g1, g2, g3, g4})
```

| Property | Value |
|---|---:|
| Length | 9 |
| Rank | 4 |
| Span size | 16 |
| Minimum distance | 4 |
| Weight distribution | `{0: 1, 4: 14, 8: 1}` |
| Doubly-even | yes |
| Self-dual | no |

## Parity/integrity coordinate

For every canonical codeword:

```text
c9 = c1 xor c2 xor c3 xor c4 xor c5 xor c6 xor c7 xor c8
```

Coordinate 9 is active and parity-valid in the canonical code.

## Transform operator

Simulation transforms use XOR translation by codeword masks:

```text
x -> x xor c
```

For a function `f` on the raw state space, the code average is:

```text
T f(x) = (1 / |C|) sum_{c in C} f(x xor c)
```

This is a code-invariant averaging operator. It should not be treated as empirical physical validation.

## Decoder bound

The decoder uses nearest canonical codewords. With `d_min = 4`, the standard correction condition is:

```text
2t < d
2(1) < 4
```

So the explicit decoder supports unique single-bit correction around canonical codewords.

```mermaid
flowchart TD
    A["Received vector"] --> B["Distances to 16 codewords"]
    B --> C{"Unique nearest?"}
    C -- "no" --> D["ambiguous"]
    C -- "yes" --> E{"distance <= 1?"}
    E -- "yes" --> F["corrected"]
    E -- "no" --> G["uncorrectable"]
```

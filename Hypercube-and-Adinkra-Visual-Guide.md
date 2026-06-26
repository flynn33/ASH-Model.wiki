# Hypercube and Adinkra Visual Guide

This guide connects the finite ASH layers to their visual representations.

## Hypercube Layer

ASH starts from `F_2^9`, the 9-bit hypercube with 512 vertices and 2,304 edges. The application-valid states form the parity-valid hyperplane with 256 states.

![Hypercube projection](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/hypercube-3d-projection.png)

## Integrity Hyperplane

```text
x_9 = x_1 xor x_2 xor x_3 xor x_4 xor x_5 xor x_6 xor x_7 xor x_8
```

This equation makes coordinate 9 an active integrity bit. It is recomputed from the eight payload coordinates in the mapping and sector-mixing workbench.

## Code Layer

The canonical rank-4 code partitions the state space into code orbits. Code-orbit averaging defines an exact projection, and the proof suite verifies `T^2 = T`.

```mermaid
flowchart LR
    A["State x"] --> B["Add all codewords c in C"]
    B --> C["Orbit x + C"]
    C --> D["Average over orbit"]
    D --> E["Code-invariant projection"]
```

## Adinkra Layer

Puncturing the invariant coordinate yields the `[8,4,4]` quotient layer. The repository verifies Garden matrix identities exactly.

![Adinkra graph](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/adinkra-graph-colored.png)

## Error-Neighborhood View

![Single-bit error view](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/single-bit-error.png)

## Visual Reading Rule

A visual is explanatory only when it is linked back to a checked file. Use `proofs/artifact-manifest.json` and the corresponding tests to determine whether a figure is current evidence or only orientation material.

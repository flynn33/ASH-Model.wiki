# Adinkra Diagrams and Hypercube Representation

ASH uses adinkra-inspired graph language as a structural and visual reference point while the executable Skir layer is code-theoretic.

## Visual assets

![Adinkra graph](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/adinkra-graph-colored.png)

![Hypercube projection](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/hypercube-3d-projection.png)

## Representation map

```mermaid
flowchart LR
    A["Adinkra-inspired graph structure"] --> B["Colored transform intuition"]
    B --> C["9-bit hypercube state space"]
    C --> D["Skir canonical code"]
    D --> E["Decoder tests and controls"]
```

## Hypercube interpretation

The raw state space is:

```text
F2^9 = {0,1}^9
```

Each vertex is a 9-bit vector. Hamming-weight planes group vectors by the number of `1` bits.

## Skir correction

Skir does not claim that every visual edge or every noisy simulation path is a decoder. Decoder claims are limited to `src/ash_code.py` and `tests/test_ash_code.py`.

The useful distinction is:

| Surface | Meaning |
|---|---|
| Hypercube | Full raw binary state space |
| Canonical code | 16-codeword Skir stabilizer layer |
| Decoder | Explicit nearest-codeword classification |
| Simulation | Visual or data demonstration of transforms and noise |

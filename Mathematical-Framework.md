# Mathematical Framework

The mathematical core is finite, executable, and exhaustively checked. It starts with a 9-bit hypercube and distinguishes the application integrity hyperplane from the full state space.

## State Space

```text
Omega_full = F_2^9
|Omega_full| = 512

Omega_valid = {x in F_2^9 : x_9 = x_1 xor ... xor x_8}
|Omega_valid| = 256
```

Coordinates 1 through 8 are payload coordinates. Coordinate 9 is active parity and integrity state, not an unused decoration.

## Canonical Code

| Property | Value |
|---|---:|
| Code parameters | `[9,4,4]` |
| Rank | 4 |
| Codewords | 16 |
| Minimum distance | 4 |
| Weight distribution | `{0:1, 4:14, 8:1}` |
| Doubly even | true |
| Self-dual in `F_2^9` | false |
| Punctured `[8,4,4]` self-dual | true |

The verified correction is that the nine-dimensional code is not self-dual. Self-duality applies only after puncturing the invariant coordinate to obtain the `[8,4,4]` quotient layer.

## Decoder Policy

The decoder accepts exact codewords and guaranteed one-bit corruptions of codewords or known affine-orbit states. Tested two-bit codeword corruptions are rejected by policy.

| Check | Current certificate value |
|---|---:|
| Full-state exact/corrected outcomes | 16 exact, 144 corrected |
| Full-state uncorrectable outcomes | 352 |
| Single-bit corrections checked | 144 |
| Two-bit corruptions rejected | 576 |
| Affine one-bit recoveries checked | 36,864 |

## Projection

Code-orbit averaging defines an exact idempotent projection:

```text
T(f)(x) = (1 / |C|) sum_{c in C} f(x + c)
T^2 = T
```

The proof certificate reports zero projection idempotence residual and confirms code-invariant output.

## Adinkra and Garden Layer

Puncturing the invariant coordinate gives a 16-vertex `Q8/C8` quotient. The Garden matrices satisfy exact integer identities, and the quotient-to-matrix isomorphism is verified.

```mermaid
flowchart TD
    A["Q9 full cube: 512 states"] --> B["Parity-valid hyperplane: 256 states"]
    B --> C["Rank-4 code orbits"]
    C --> D["16 finite quotient classes"]
    D --> E["Q8/C8 Adinkra quotient"]
    E --> F["Garden matrix identities"]
```

## Evidence Files

- `src/ash_model/code.py`
- `src/ash_model/hypercube.py`
- `src/ash_model/projection.py`
- `src/ash_model/adinkra.py`
- `tests/test_code.py`
- `tests/test_bits_hypercube.py`
- `tests/test_projection_adinkra.py`
- `proofs/computational-certificate.md`

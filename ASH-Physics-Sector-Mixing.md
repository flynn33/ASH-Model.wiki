# ASH Physics Sector Mixing

Sector-mixing resolution pass 002 adds a separate eight-payload-coordinate workbench. It resolves a finite parity-sector issue without redefining the existing nine-coordinate finite-observer kernel.

## Scope

The existing ASH-Physics kernel acts on the 256 parity-valid states using pair flips over all nine coordinates. Pass 002 adds a payload workbench over `F_2^8`, then recomputes the ninth integrity coordinate after each refresh.

```text
payload = (x_1, ..., x_8)
physical_state = (x_1, ..., x_8, x_1 xor ... xor x_8)
```

## The Sector Issue

Pair flips on the eight payload coordinates preserve payload Hamming-weight parity. Without a refresh step, the payload graph splits into two 128-state communicating classes.

```mermaid
flowchart LR
    A["F_2^8 payload states"] --> B["Pair-only payload flips"]
    B --> C["Even payload sector: 128 states"]
    B --> D["Odd payload sector: 128 states"]
    C -. no bridge .- D
```

## Mixed Kernel

The sector-refresh kernel flips one payload coordinate uniformly, then recomputes the integrity bit. The mixed workbench kernel is:

```text
K_epsilon = (1 - epsilon) K_pair + epsilon S
```

where `K_pair` is the payload pair-flip kernel and `S` is the sector-refresh kernel.

## Implemented API

| Function | Purpose |
|---|---|
| `payload_state_space()` | Enumerate all 256 payload states |
| `payload_to_physical_state(payload)` | Add recomputed integrity bit |
| `payload_pair_flip_transition(probability=1.0, lazy=True)` | Payload pair-flip kernel |
| `sector_refresh_transition()` | Single-payload-coordinate refresh kernel |
| `mixed_sector_transition(epsilon, pair_probability=1.0)` | Convex mixed workbench kernel |
| `payload_pair_flip_eigenvalue(mode_weight, probability=1.0)` | Pair-flip Walsh-mode eigenvalue |
| `sector_refresh_eigenvalue(mode_weight)` | Sector-refresh eigenvalue |
| `mixed_sector_eigenvalue(mode_weight, epsilon, pair_probability=1.0)` | Mixed-kernel eigenvalue |

## Verified Results

| Result | Status |
|---|---|
| Pair-only payload kernel has two 128-state sectors | Verified |
| Sector refresh flips payload parity | Verified |
| Integrity bit is recomputed after refresh | Verified |
| Mixed kernel is stochastic | Verified |
| Mixed kernel is symmetric | Verified |
| Uniform 256-state payload law is stationary | Verified |
| Spectrum matches closed-form Walsh-mode formula | Verified |
| Former sector mode shifts from `1` to `1 - 2 epsilon` | Verified |

## Evidence Assets

| Asset | Role |
|---|---|
| `src/ash_model/physics.py` | Implementation |
| `tests/test_sector_mixing.py` | Regression tests |
| `proofs/sector-mixing-resolution.md` | Proof note |
| `config/ash_physics_sector_mixing_v1.json` | Workbench configuration |
| `data/ash-physics-sector-mixing/` | CSV evidence and upstream manifest |
| `figures/ash-physics-sector-mixing/` | Visual diagnostics |
| `tools/reproduce_sector_mixing.py` | Reproduction command |

## Visual Evidence

![Sector mass over time](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/ash-physics-sector-mixing/sector_mass_vs_time.png)

![Gap versus epsilon](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/ash-physics-sector-mixing/gap_vs_epsilon.png)

![Total variation convergence](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/ash-physics-sector-mixing/tv_convergence.png)

## Reproduce

```bash
python tools/reproduce_sector_mixing.py --output-dir .
python -m pytest tests/test_sector_mixing.py -q
```

## Scientific Boundary

`epsilon` is a finite-observer workbench parameter. It is not a measured physical constant and is not evidence for observed cosmology.

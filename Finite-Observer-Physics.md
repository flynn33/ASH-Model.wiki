# Finite-Observer Physics

ASH-Physics v0.2 adds a conservative finite-observer interpretation over the verified finite ASH kernel. It is a closed finite stochastic layer, not a completed physical cosmology.

## State Ontology

A local physical state is a parity-valid ASH state:

```text
x = (x_1, ..., x_9) in F_2^9
x_9 = x_1 xor ... xor x_8
```

The admissible physical state space has 256 states. A finite observer is represented by a probability law `rho` over those states.

## Baseline Dynamics

The baseline microscopic evolution is the lazy pair-flip Markov kernel:

```text
K_p(x, y) = probability of staying fixed or flipping one unordered coordinate pair
```

Properties verified in the repository:

| Property | Status |
|---|---|
| Preserves parity-valid state space | Verified |
| Stochastic row sums | Verified |
| Symmetric transition matrix | Verified |
| Uniform stationary law | Verified |
| Continuous-time generator row sums | Verified |
| Pair-flip graph degree | 36 |
| Pair-flip graph edge count | 4,608 |
| Pair-flip Laplacian spectral gap | 16 |

## Bridge Observables

The implemented bridge returns dimensionless finite-observer quantities:

```text
mean_hamming_weight(rho) = sum_x rho(x) |x|
order_parameter(rho) = 1 - 2 mean_hamming_weight(rho) / 9
entropy_bits(rho) = -sum_x rho(x) log2 rho(x)
parity_valid_probability(rho) = sum_{x admissible} rho(x)
```

These are deterministic internal observables. They do not yet carry SI units or map directly to telescope, laboratory, or gravitational data products.

## Background Lumping

The finite background equation is the exact Hamming-weight lumping of the pair-flip dynamics. The even-weight levels are:

```text
0, 2, 4, 6, 8
```

The proof certificate reports shell degeneracies:

```text
[1, 36, 126, 84, 9]
```

Uniform background moments are exactly checked, including mean Hamming weight `4.5`, variance `2.25`, order parameter `0.0`, and entropy `8.0` bits.

## Finite Perturbation Factors

The perturbation layer uses bounded lazy pair-flip mode factors. These are finite spectral factors of the pair-flip transition operator and should not be described as continuum metric perturbations.

## Current Extensions

```mermaid
flowchart LR
    A["Parity-valid 256-state law"] --> B["Pair-flip kernel"]
    B --> C["Hamming-weight background"]
    B --> D["Mode factors"]
    B --> E["Sector-mixing workbench"]
    C --> F["Background bridge diagnostics"]
```

- [ASH Physics Sector Mixing](ASH-Physics-Sector-Mixing) records pass 002.
- [Background Bridge Pass 003](Background-Bridge-Pass-003) records pass 003 synthetic recovery and diagnostics.

## Boundary

The finite-observer layer proves internal consistency. It does not derive physical spacetime, a metric, an equation of state, a quantum Born rule, or external cosmological observations.

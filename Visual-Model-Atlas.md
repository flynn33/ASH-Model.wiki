# Visual Model Atlas

The visual atlas gives a fast route from images to repository evidence. Each image should be read together with its source file and verification command.

## Atlas

| Visual | Repository path | Primary interpretation |
|---|---|---|
| Hypercube projection | `figures/hypercube-3d-projection.png` | Finite state geometry orientation |
| Adinkra graph | `figures/adinkra-graph-colored.png` | Quotient and Garden layer orientation |
| Branch topology | `figures/branch-topology.png` | Depth-4 branch tree structure |
| Single-bit error | `figures/single-bit-error.png` | Decoder neighborhood illustration |
| Simulation histogram | `figures/simulation-histogram.png` | Controlled finite-hypercube occupancy baseline |
| Sector mass over time | `figures/ash-physics-sector-mixing/sector_mass_vs_time.png` | Payload-sector refresh behavior |
| Spectral gap versus epsilon | `figures/ash-physics-sector-mixing/gap_vs_epsilon.png` | Sector-mixing workbench spectrum |
| Total variation convergence | `figures/ash-physics-sector-mixing/tv_convergence.png` | Convergence diagnostic for the workbench |

## Hypercube Projection

![Hypercube projection](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/hypercube-3d-projection.png)

## Branch Topology

![Branch topology](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/branch-topology.png)

## Simulation Histogram

![Simulation histogram](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/simulation-histogram.png)

## Sector Mixing Diagnostics

![Sector mass over time](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/ash-physics-sector-mixing/sector_mass_vs_time.png)

![Gap versus epsilon](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/ash-physics-sector-mixing/gap_vs_epsilon.png)

![Total variation convergence](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/ash-physics-sector-mixing/tv_convergence.png)

## Refresh Rule

If code, data, or figure source changes, refresh artifacts intentionally and verify hashes:

```bash
python tools/generate_artifacts.py --refresh-figures
python tools/check_generated_outputs.py . --include-manuscript
```

## Boundary

Figures help communicate structure. They do not upgrade synthetic diagnostics into external validation, and they do not substitute for the proof certificate or tests.

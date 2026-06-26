# Evidence and Artifacts

ASH keeps evidence files in the repository so claims can be traced to deterministic code, proof certificates, data files, figures, manifests, and tests.

## Evidence Stack

```mermaid
flowchart TD
    A["Source code"] --> B["Generated data files"]
    A --> C["Proof certificate"]
    A --> D["Figures"]
    B --> E["Artifact manifest"]
    C --> F["Repository verification"]
    D --> F
    E --> F
    F --> G["Wiki and documentation claims"]
```

## Core Evidence Files

| Path | Role |
|---|---|
| `proofs/computational-certificate.md` | Human-readable proof certificate |
| `proofs/computational-certificate.json` | Machine-readable proof certificate |
| `proofs/artifact-manifest.json` | Hashes for generated data and figures |
| `proofs/manuscript-manifest.json` | Manuscript source-input manifest |
| `data/ash-state-reference.csv` | All 512 states and metadata |
| `data/codewords.csv` | All 16 canonical codewords and syndromes |
| `data/branch-topology.json` | Complete depth-4 branch topology |
| `data/ablation-results.csv` | Controlled simulation ablations |
| `validation/background_bridge/pass_003/outputs/validation_summary.json` | Pass 003 diagnostics |

## Figure Set

| Figure | Meaning |
|---|---|
| `figures/hypercube-3d-projection.png` | Visual projection of finite hypercube structure |
| `figures/adinkra-graph-colored.png` | Colored Adinkra quotient visualization |
| `figures/branch-topology.png` | Branch topology view |
| `figures/single-bit-error.png` | Decoder error-neighborhood visualization |
| `figures/simulation-histogram.png` | Controlled simulation histogram |
| `figures/simulation-histogram-generated.png` | Regenerated histogram artifact |
| `figures/ash-physics-sector-mixing/*.png` | Sector-mixing pass 002 diagnostics |

## Artifact Policy

Artifacts support claims only when they are versioned, reproducible, and linked to a verification command. A stale image, unchecked CSV, or copied summary should not be treated as evidence.

## Rebuild Commands

```bash
python tools/generate_artifacts.py
python tools/build_manuscript.py
python tools/run_proof_suite.py
python tools/check_generated_outputs.py . --include-manuscript
python tools/verify_repository.py
```

## Citation Boundary

When citing the repository, identify which layer the evidence supports:

| Evidence type | Supports | Does not support |
|---|---|---|
| Proof certificate | Finite algebra and finite-observer consistency | External physical validation |
| Controlled simulation | Deterministic implementation behavior | Unique cosmological mechanism |
| Sector-mixing data | Finite workbench behavior | Measured physical mixing constant |
| Background bridge output | Synthetic recovery diagnostics | Observed cosmology |

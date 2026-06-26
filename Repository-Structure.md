# Repository Structure

The repository is organized around a verified Python reference implementation, deterministic evidence artifacts, documentation, and research boundary files.

## Top-Level Map

| Path | Purpose |
|---|---|
| `src/ash_model/` | Canonical package implementation |
| `tests/` | Exhaustive, unit, regression, and repository tests |
| `tools/` | Artifact, proof, validation, audit, and reproduction commands |
| `scripts/` | Utility scripts and entrypoints |
| `config/` | Versioned mapping and sector-mixing configuration |
| `data/` | Generated and imported evidence data |
| `figures/` | Evidence-linked figures |
| `proofs/` | Proof certificates, theorem catalogs, manifests |
| `docs/` | Specifications, audits, research docs, publication maps |
| `theory/` | Finite-observer postulates and physical boundary documents |
| `phenomenology/` | Bridge and observable specifications |
| `validation/` | Validation programs, pass outputs, readiness status |
| `predictions/` | Prediction-ledger mechanics and falsification criteria |
| `wiki/` | Tracked wiki mirror in the main repository |

## Package Modules

| Module | Role |
|---|---|
| `bits.py` | Bit operations, parity, integrity bit handling |
| `code.py` | Canonical code, decode policy, orbit operations |
| `hypercube.py` | State enumeration, graph geometry, spectra |
| `projection.py` | Code-orbit averaging projection |
| `adinkra.py` | Quotient graph and Garden matrices |
| `features.py` | Image and video feature mapping |
| `branching.py` | Branch tree and message aggregation |
| `reconstruction.py` | Candidate reconstruction and source-consistency scoring |
| `pipeline.py` | End-to-end mapping pipeline |
| `simulation.py` | Controlled simulation and ablation utilities |
| `physics.py` | Finite-observer dynamics and sector-mixing workbench |
| `empirical.py` | Calibration and likelihood mechanics |
| `cosmology.py` | Dimensionless standard-baseline comparator |
| `background_bridge.py` | Pass 003 synthetic background bridge |
| `prediction_ledger.py` | Prediction hash-lock validation |

## Publication Surfaces

```mermaid
flowchart TD
    A["Main repository"] --> B["Tracked wiki mirror: wiki/"]
    A --> C["Docs and evidence files"]
    B --> D["Live GitHub wiki repository"]
    C --> D
```

The tracked `wiki/` directory and the live GitHub wiki are separate surfaces. This publication updates the live wiki directly from the current main repository snapshot.

# Research Paper Guide

The manuscript and supporting proof files are tied to the repository state. Treat the manuscript as a publication artifact backed by deterministic source inputs and generated manifests.

## Manuscript Sources

| Path | Role |
|---|---|
| `latex/main.tex` | Primary LaTeX source |
| `docs/ASH-research-paper.md` | Markdown research paper text |
| `docs/ASH-Model-Preprint-v1.pdf` | Committed preprint artifact |
| `proofs/manuscript-manifest.json` | Source-input hash manifest |

## Rebuild Policy

After changing manuscript source, bibliography inputs, figures, or the committed PDF, refresh the manuscript manifest:

```bash
python tools/generate_artifacts.py --refresh-figures
python tools/build_manuscript.py
python tools/check_generated_outputs.py . --include-manuscript
```

## Paper Claim Boundary

The paper may cite:

- finite algebra and code results;
- deterministic mapping semantics;
- controlled simulation baselines;
- finite-observer stochastic mechanics;
- sector-mixing workbench results;
- synthetic background-bridge diagnostics.

The paper should not state external cosmology validation unless the required data, likelihoods, baselines, and prediction-lock evidence exist in the repository.

## Recommended Reading Order

1. `docs/canonical-computational-specification.md`
2. `docs/mathematical-proof.md`
3. `proofs/computational-certificate.md`
4. `docs/ash-physics-validation/README.md`
5. `docs/ash-cosmology/background-bridge/pass-003/SCIENTIFIC_STATUS.md`

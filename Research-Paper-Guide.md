# Research Paper Guide

The ASH Model paper exists in two main forms:

| File | Purpose |
|---|---|
| `docs/ASH-research-paper.md` | GitHub-readable manuscript narrative |
| `latex/main.tex` | Publication-oriented LaTeX source |

## Paper structure

```mermaid
flowchart TD
    A["Abstract"] --> B["Introduction"]
    B --> C["Related work"]
    C --> D["Mathematical framework"]
    D --> E["Simulation methodology"]
    E --> F["Results"]
    F --> G["Discussion"]
    G --> H["Conclusion"]
    H --> I["Appendix proofs"]
```

## Main concepts

| Concept | Where to look |
|---|---|
| 9D binary hypercube | Introduction and Mathematical Framework |
| Adinkra-inspired transformations | Related Work and Mathematical Framework |
| Error-correcting code framing | Mathematical Framework and Appendix |
| Simulation method | Simulation Methodology |
| Gaussian-like occupancy | Results |
| Axioms of existence | Discussion and `axioms-of-existence.json` |

## Figure references

| Figure | File |
|---|---|
| Hypercube projection | `figures/hypercube-3d-projection.png` |
| Colored adinkra graph | `figures/adinkra-graph-colored.png` |
| Single-bit error | `figures/single-bit-error.png` |
| Simulation histogram | `figures/simulation-histogram.png` |

## Compile the LaTeX version

```bash
cd latex
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

## Citation text

Use the repository citation:

```text
Daley, J. (2025). "Adinkra-Stabilized Hypercube Model (ASH Model): A Theoretical Framework for 9-Dimensional Procedural Cosmology." Preprint, in preparation.
```

## Reading with appropriate caution

The paper is a theoretical and computational model. Treat these as distinct:

| Layer | How to evaluate |
|---|---|
| Code behavior | Run scripts and audit outputs |
| Mathematical derivations | Check formulas and validation reports |
| Interpretive cosmology | Read as theoretical framing unless separately validated |
| Future extensions | Treat as roadmap, not implemented behavior |

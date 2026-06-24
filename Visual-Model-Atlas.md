# Visual Model Atlas

This page collects the wiki's main explanatory plates. Each visual has a specific evidence role. The goal is not to decorate the model; it is to make the model's layered synthesis easier to read without inflating the claims.

## 1. Layered cosmological synthesis

![ASH Model layered cosmological synthesis](assets/ash-cosmology-synthesis.svg)

This plate is the highest-level map of the model.

| Visual layer | Meaning |
|---|---|
| Incoming structures | The model draws from hypercube geometry, adinkra language, code constraints, string-dimension context, and modal ontology |
| Central state-space figure | The finite realm substrate: `F2^9`, with `2^9 = 512` states |
| Observable surfaces | What the repository can show: simulations, L-system branching, axioms, and claim boundaries |
| Reading invariant | The intended sequence: geometry -> code/symmetry -> dynamics -> axioms -> interpretation |

## 2. Hamming shell structure

![Hamming shell structure](assets/ash-hamming-shells.svg)

This plate explains why the model's middle planes matter. The 9D hypercube has 10 Hamming-weight planes, and the central planes contain the most states:

```text
1, 9, 36, 84, 126, 126, 84, 36, 9, 1
```

That baseline is essential when reading simulation output. It prevents the wiki from treating a middle-heavy histogram as mysterious before considering the geometry.

## 3. Transformation and evidence pipeline

![Transformation and evidence pipeline](assets/ash-transform-evidence.svg)

This plate shows the executable chain:

1. states are transformed with XOR masks;
2. the codeword examples are constrained by doubly-even weight;
3. `simulation.py` adds stochastic bit-flip noise;
4. `src/simulate.py` grows an L-system branch list;
5. `tools/audit_simulation_data.py` verifies the CSV structure and Hamming distribution.

## 4. Axiom foundation

![Axiom foundation](assets/ash-axiom-foundation.svg)

This plate separates ontology from simulation. The axioms are not measured outputs; they are the model's interpretive foundation.

| Axiom | Role |
|---|---|
| A1 Relational existence | A thing exists through relation |
| A2 Structural compressibility | Real patterns are rule-compressible |
| A3 Multi-scale persistence | Identity survives coarse-graining |
| A4 Energetic cost of erasure | Structured information is not free to erase |
| A5 Self-reference | Consciousness requires an updating self-model |

## 5. Claim discipline

![Claim discipline map](assets/ash-validation-map.svg)

This plate is the credibility guardrail. It keeps four categories separate:

| Category | Examples |
|---|---|
| Implemented behavior | 9-bit states, XOR transforms, bit-flip noise, CSV output |
| Validation evidence | syntax checks, JSON checks, data audit, validation reports |
| Theoretical framing | adinkra language, coding-theory analogy, axioms, cosmological interpretation |
| Boundary | the repository does not establish empirical proof of physical cosmology |

## 6. Mobile reading stack

![Mobile ASH model stack](assets/ash-mobile-model-stack.svg)

The desktop synthesis plate is intentionally broad. This portrait version preserves the same claim at narrow widths: the model is a stack of layers, and each layer has a different evidentiary status.

## Design principles

- Use diagrams as arguments, not decoration.
- Keep values and formulas readable in text around the images.
- Preserve the distinction between executable evidence and theoretical interpretation.
- Use color consistently: teal for geometry/simulation, gold for code/branching, crimson for noise/boundaries, blue for theory/framing, graphite for structure.
- Prefer direct labels and explanatory captions over legends.

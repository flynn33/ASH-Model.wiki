# Axioms of Existence

The file `axioms-of-existence.json` defines five foundational axioms for the ASH Model. These axioms provide the interpretive layer for existence, persistence, relation, information, and consciousness.

![Axiom foundation](assets/ash-axiom-foundation.svg)

## Axiom map

```mermaid
flowchart TD
    A["Axioms of existence"] --> A1["A1 Relational Existence"]
    A --> A2["A2 Structural Compressibility"]
    A --> A3["A3 Multi-Scale Persistence"]
    A --> A4["A4 Energetic Cost of Erasure"]
    A --> A5["A5 Self-Reference for Consciousness"]

    A1 --> R["Entities require relations"]
    A2 --> S["Real patterns compress"]
    A3 --> P["Entities persist across scale"]
    A4 --> E["Erasure has cost"]
    A5 --> C["Consciousness requires self-modeling"]
```

## A1: Relational Existence

Summary:

> An entity exists in a world only if it participates in at least one relation with another entity.

Formal statement from the repository:

```text
Given a world W = (X, R), x in X exists in W iff there exists y in X with y != x such that (x, y) in R or (y, x) in R.
```

Interpretation:

- existence is relational, not isolated;
- graph edges and world relations matter;
- a completely disconnected item has no operational presence in the modeled world.

## A2: Structural Compressibility

Summary:

> An entity is a real pattern if its description can be compressed into a shorter rule set than its raw data.

Formal statement:

```text
For encoding E(x) with length |E(x)| and Kolmogorov complexity K(x), an entity exists as a distinct pattern if K(x) + c < |E(x)| for some constant c > 0.
```

Interpretation:

- structure is more than random data;
- recurring rules distinguish patterns from noise;
- compressibility connects the model to information theory.

## A3: Multi-Scale Persistence

Summary:

> A real entity persists as a recognizable pattern across time and scale.

Formal statement:

```text
For coarse-graining operators G_s and metric d on the pattern space, x exists robustly if d(G_s(x), G_s'(x)) <= epsilon for s, s' in some interval.
```

Interpretation:

- persistence requires stability under changes of resolution;
- the same pattern should remain recognizable across levels;
- this axiom connects identity to multi-scale invariance.

## A4: Energetic Cost of Erasure

Summary:

> Erasing a structured pattern requires non-zero energy.

Formal statement:

```text
E_erase >= k_B T ln(2) * H(x)
```

Interpretation:

- structure has physical and informational cost;
- erasure is not free when entropy-bearing information is present;
- persistence and conservation are connected.

## A5: Self-Reference for Consciousness

Summary:

> A system is conscious if it contains a substructure that models itself and updates that model in response to its own state.

Formal statement:

```text
For system S with state space Sigma and subsystem M subset Sigma, S is conscious iff there exists decoding map pi and distance metric d such that d(pi(M(t)), S(t)) < delta, and M(t+1) = f(M(t), S(t)).
```

Interpretation:

- consciousness requires a self-model;
- that self-model must update over time;
- the axiom distinguishes structural existence from subjectivity.

## Relationship to the executable model

```mermaid
flowchart LR
    A1["A1 relations"] --> H["Hypercube graph"]
    A2["A2 compression"] --> C["Codeword rules"]
    A3["A3 persistence"] --> S["Stable distributions"]
    A4["A4 erasure cost"] --> N["Noise resilience framing"]
    A5["A5 self-reference"] --> I["Interpretive consciousness layer"]
```

The axioms do not replace simulation evidence. They define a conceptual vocabulary for interpreting the model.

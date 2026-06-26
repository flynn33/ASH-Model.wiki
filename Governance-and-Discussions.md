# Governance and Discussions

This page summarizes repository governance surfaces that affect published claims, evidence, and documentation.

## Governance Surfaces

| Surface | Purpose |
|---|---|
| Pull requests | Review code, docs, evidence, and verification output |
| Issues and discussions | Track research questions, blockers, and design choices |
| Wiki | Publish public-facing technical orientation |
| Proof and validation files | Anchor claims to reproducible evidence |
| Prediction ledger | Register future predictions before evaluation |

## Pull Request Lifecycle

```mermaid
flowchart LR
    A["Scope change"] --> B["Edit source"]
    B --> C["Run verification"]
    C --> D["Review diff"]
    D --> E["Publish branch"]
    E --> F["Merge after checks"]
```

## Documentation Rule

Documentation must describe what the current repository supports. Roadmaps, postulates, and future work should remain clearly separated from implemented and verified results.

## Discussion Rule

Open research questions are allowed and useful. They should be recorded as questions or blockers until code, tests, data, and validation evidence support a stronger status.

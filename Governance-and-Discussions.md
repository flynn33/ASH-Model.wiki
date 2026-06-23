# Governance and Discussions

The repository includes contribution rules, pull request checks, discussion routing, topic seeding, and moderation automation.

## Governance surfaces

| Surface | File |
|---|---|
| Contribution process | `CONTRIBUTING.md` |
| Pull request template | `.github/pull_request_template.md` |
| Code of conduct | `CODE_OF_CONDUCT.md` |
| Discussion response automation | `docs/governance/github_automation_agents.md` |
| Moderation policy | `docs/governance/discussion_moderation_policy.md` |
| Workflow definitions | `.github/workflows/*.yml` |

## Pull request lifecycle

```mermaid
flowchart TD
    A["Open an issue"] --> B["Create focused branch"]
    B --> C["Make scoped changes"]
    C --> D["Run validation commands"]
    D --> E["Open pull request"]
    E --> F["CI and policy checks"]
    F --> G["Review"]
    G --> H["Merge or revise"]
```

## Discussion automation

The repository defines three discussion-response families:

| Agent family | Primary sources |
|---|---|
| Technical | scripts, tools, workflows, validation reports |
| Support | README, contributing guide, wiki, PR template |
| Research/theory | paper, axioms, validation reports, LaTeX |

Routing flow:

```mermaid
flowchart LR
    A["New discussion or comment"] --> B["Classify topic"]
    B --> C{"Scope"}
    C -- "technical" --> D["Technical response path"]
    C -- "support" --> E["Support response path"]
    C -- "research/theory" --> F["Research response path"]
    D --> G["Repository-grounded reply"]
    E --> G
    F --> G
    G --> H["Fallback if no repository source exists"]
```

## Topic seeding

The topic seeder derives discussion topics from repository truth:

- wiki headings;
- mapped wiki pages;
- research-paper headings;
- configured discussion categories.

It creates at most one new topic per family and at most three topics per run.

## Moderation model

The moderation workflow applies repository-defined categories:

| Category | Action |
|---|---|
| racist or ethnically demeaning slurs | remove content and log incident |
| vulgar or obscene language | remove content and log incident |
| harassment or demeaning attacks | remove content and log incident |
| threats or intimidation | remove content and log incident |

Optional user blocking is attempted only for severe categories when the owner provides an admin token.

## CI checks

```mermaid
flowchart TD
    A["Pull request or push"] --> B["Install dependencies"]
    B --> C["Python syntax checks"]
    C --> D["JSON validation"]
    D --> E["Bytecode compilation"]
    E --> F["Discussion config validation"]
    F --> G["Data integrity audit"]
```

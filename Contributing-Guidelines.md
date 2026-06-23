# Contributing Guidelines

Contributions should be scoped, reproducible, and connected to an issue.

## Required process

1. Open an issue before implementation.
2. Create a focused branch.
3. Keep changes limited to the agreed scope.
4. Update documentation when behavior, commands, paths, or outputs change.
5. Run local validation before opening a pull request.
6. Complete the pull request template.

## Branch naming examples

```text
feature/<short-description>
fix/<short-description>
docs/<short-description>
```

## Validation commands

```bash
python -m pip install numpy matplotlib sympy
python -m py_compile simulation.py src/simulate.py src/derive-9-properties.py tools/audit_simulation_data.py scripts/github/discussion_agent.py scripts/github/discussion_topic_agent.py scripts/github/discussion_moderation_agent.py
python -m json.tool axioms-of-existence.json > /dev/null
python -m compileall -q simulation.py src tools scripts
python scripts/github/discussion_agent.py --validate-config --root .
python scripts/github/discussion_topic_agent.py --validate-config --root .
python scripts/github/discussion_moderation_agent.py --validate-config --root .
python tools/audit_simulation_data.py
```

## Change categories

| Category | Examples | Documentation impact |
|---|---|---|
| Theory | proofs, axioms, paper text | update docs and references |
| Simulation | parameters, dynamics, outputs | update README, Simulation Guide, validation notes |
| Data | CSV regeneration, figures | update audit docs and expected outputs |
| Tooling | scripts, CI, workflows | update Codebase Overview and validation commands |
| Governance | contribution rules, moderation | update governance docs |

## Pull request expectations

Each pull request should include:

- concise summary;
- linked issue;
- change classification;
- validation commands and outcomes;
- risks, limitations, or follow-up work.

## Review focus

Maintainers should check:

```mermaid
flowchart TD
    A["Pull request"] --> B["Scope matches issue"]
    B --> C["Code runs"]
    C --> D["Data and docs stay aligned"]
    D --> E["Claims remain supportable"]
    E --> F["License and conduct requirements respected"]
```

## Documentation rule

When a change alters user-visible behavior, update the docs in the same pull request. User-visible behavior includes:

- command names;
- file paths;
- generated outputs;
- dependency requirements;
- validation outcomes;
- mathematical or theoretical claims.

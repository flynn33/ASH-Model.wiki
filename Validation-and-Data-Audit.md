# Validation and Data Audit

This page collects the commands and evidence used to verify the repository.

![Claim discipline map](assets/ash-validation-map.svg)

## Validation stack

```mermaid
flowchart TD
    A["Repository checkout"] --> B["Python syntax checks"]
    A --> C["JSON validation"]
    A --> D["Bytecode compilation"]
    A --> E["Discussion tool config validation"]
    A --> F["Simulation data audit"]

    B --> G["CI confidence"]
    C --> G
    D --> G
    E --> G
    F --> G
```

## Core commands

Run from the repository root:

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

## Data audit expectations

`tools/audit_simulation_data.py` validates `data/simulation-results.csv` against constants read directly from `src/simulate.py`.

| Check | Expected |
|---|---|
| `NUM_AGENTS` | 1000 rows |
| `DIM` | 9 columns |
| malformed rows | 0 |
| transform parity | identity after 1000 fixed XOR applications |
| final output | `RESULT: PASS` |

## Audit pipeline

```mermaid
flowchart LR
    A["Parse src/simulate.py"] --> B["Extract NUM_AGENTS, DIM, TICKS"]
    C["Read data/simulation-results.csv"] --> D["Validate header and rows"]
    B --> E["Compare expected shape"]
    D --> E
    E --> F["Compute Hamming weights"]
    F --> G["Report unique states and distribution"]
    G --> H["PASS or FAIL"]
```

## Current documented result

The repository audit report records:

```text
ASH data audit
- Source constants: NUM_AGENTS=1000, DIM=9, TICKS=1000
- CSV header columns: 9
- Valid rows: 1000
- Inferred row width: 9
- Unique binary states: 427
- Hamming weight distribution: {1: 24, 2: 63, 3: 145, 4: 238, 5: 255, 6: 170, 7: 78, 8: 25, 9: 2}
- Transform parity after TICKS: identity (because same codeword is used every tick)

RESULT: PASS
```

## Validation reports

| Report | Purpose |
|---|---|
| `docs/repository-review.md` | Repository consistency and reproducibility review |
| `docs/data-accuracy-audit.md` | CSV structure and numerical sanity checks |
| `docs/python-code-validation.md` | Python script validation summary |
| `docs/consistency-validation-report.md` | Code, data, documentation, and mathematics alignment |
| `docs/mathematical-accuracy-review.md` | Formula and implementation checks |

## Known reproducibility gap

`docs/repository-review.md` notes that the repository documents dependency installation directly but does not yet include a dependency manifest such as `requirements.txt` or `pyproject.toml`.

Practical workaround:

```bash
python -m pip install numpy matplotlib sympy
```

## Claim discipline

Use the validation reports to separate these categories:

| Category | Examples |
|---|---|
| Directly implemented | state vectors, XOR transforms, CSV generation, histogram rendering |
| Validated by scripts | Python syntax, JSON structure, CSV shape, Hamming distribution sanity |
| Theoretical framing | adinkra-inspired code language, modal axioms, high-dimensional interpretation |
| Not established by validation alone | empirical physical cosmology or complete quantum dynamics |

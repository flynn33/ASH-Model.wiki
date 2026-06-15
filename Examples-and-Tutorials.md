# Examples and Tutorials

This page uses current repository paths.

## Example 1: Inspect the canonical code

```bash
python src/ash_code.py
```

Expected output is a JSON summary containing length, rank, span size, minimum distance, weight distribution, parity validity, and self-dual status.

## Example 2: Run the test suite

```bash
python -m pytest -q
```

The Skir tests validate rank, span size, doubly-even closure, minimum distance, coordinate 9 parity, and decoder behavior.

## Example 3: Generate a visual simulation

```bash
python simulation.py
```

This writes:

```text
figures/simulation-histogram-generated.png
```

## Example 4: Generate CSV data

```bash
python src/simulate.py
```

This writes:

```text
data/simulation-results.csv
```

## Example 5: Run Skir controls

```bash
python tools/run_simulation_controls.py --quick
```

This writes:

```text
data/simulation-controls.json
```

## Tutorial flow

```mermaid
flowchart TD
    A["Inspect code summary"] --> B["Run tests"]
    B --> C["Run visual simulation"]
    C --> D["Run data simulation"]
    D --> E["Run controls"]
    E --> F["Read validation docs"]
```

## Read next

- [[Skir Canonical Code|Skir-Canonical-Code]]
- [[Skir Validation and Controls|Skir-Validation-and-Controls]]
- [[Simulation Guide|Simulation-Guide]]

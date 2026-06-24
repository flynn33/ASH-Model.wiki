# Simulation Guide

The repository exposes two simulation entry points with different goals.

![Transformation and evidence pipeline](assets/ash-transform-evidence.svg)

## Script comparison

| Script | Goal | Agents | Ticks | Primary output |
|---|---:|---:|---:|---|
| `simulation.py` | visualization-focused run | 2000 | 2000 | `figures/simulation-histogram-generated.png` |
| `src/simulate.py` | CSV data generation | 1000 | 1000 | `data/simulation-results.csv` |

## Decision guide

```mermaid
flowchart TD
    A["What do you want to inspect?"] --> B{"Final occupancy chart?"}
    B -- "yes" --> C["Run simulation.py"]
    B -- "no" --> D{"Raw binary states?"}
    D -- "yes" --> E["Run src/simulate.py"]
    D -- "no" --> F{"Data integrity?"}
    F -- "yes" --> G["Run tools/audit_simulation_data.py"]
    F -- "no" --> H["Read docs/ASH-research-paper.md"]
```

## `simulation.py`

Run:

```bash
python simulation.py
```

What it does:

1. initializes 2000 agents as random 9-bit states;
2. repeatedly applies one randomly selected codeword transformation;
3. applies low-probability single-bit noise;
4. records Hamming-weight occupancy at every tick;
5. renders the final occupancy distribution.

Core loop:

```mermaid
sequenceDiagram
    participant Agents
    participant Codeword
    participant Noise
    participant Histogram

    Agents->>Codeword: select random mask
    Codeword->>Agents: apply XOR transform
    Noise->>Agents: maybe flip one bit per agent
    Agents->>Histogram: count Hamming weights
```

Output figure:

![Simulation histogram](https://raw.githubusercontent.com/flynn33/ASH-Model/main/figures/simulation-histogram.png)

## `src/simulate.py`

Run:

```bash
python src/simulate.py
```

What it does:

1. initializes 1000 agents as random 9-bit states;
2. applies the fixed doubly-even vector `[1,1,1,1,0,0,0,0,0]`;
3. grows an L-system branch list every 100 ticks;
4. computes Hamming-weight distribution;
5. writes the final agent matrix to CSV.

Branch growth:

```mermaid
flowchart LR
    B0["F"] --> B1["F, F+, F-"]
    B1 --> B2["9 branches"]
    B2 --> B3["27 branches"]
    B3 --> B4["..."]
```

The branch sequence is cumulative because `branches` is updated at each checkpoint.

## Data output format

`data/simulation-results.csv` contains:

- one header row;
- 1000 data rows;
- 9 columns named `dim1` through `dim9`;
- binary state values written as numeric CSV values.

Example shape:

```text
dim1,dim2,dim3,dim4,dim5,dim6,dim7,dim8,dim9
0.000000000000000000e+00,1.000000000000000000e+00,...
```

## Interpreting Hamming-weight distributions

A 9-bit random distribution naturally concentrates near the middle planes:

```text
mean = 9 * 0.5 = 4.5
```

This is why validation reports describe Gaussian-like occupancy centered near planes 4 and 5.

![Hamming shell structure](assets/ash-hamming-shells.svg)

## Regeneration workflow

```mermaid
flowchart TD
    A["Run src/simulate.py"] --> B["Write data/simulation-results.csv"]
    B --> C["Run tools/audit_simulation_data.py"]
    C --> D{"Audit passes?"}
    D -- "yes" --> E["Data file is structurally consistent"]
    D -- "no" --> F["Inspect row count, width, and constants"]
```

## Reproducibility note

The simulation scripts use random initialization. Exact numeric distributions can vary between runs unless random seeds are added. The repository validation focuses on structural consistency, codeword constraints, and expected distribution shape.

# Background Bridge Pass 003

Pass 003 adds a scoped synthetic-validation track for the ASH background bridge. It tests whether the implemented bridge can recover its own injected parameters and reject matched controls under deterministic conditions.

## Classification

| Item | Classification |
|---|---|
| Bridge template | Phenomenological synthetic test template |
| Data source | Synthetic data emitted from fixed parameters |
| External datasets | Not included |
| Observational validation | Not claimed |
| Current value | Numerical diagnostics and recovery tests |

## Implemented Observables

The module `src/ash_model/background_bridge.py` computes:

- `H(z)`
- transverse comoving distance `D_M(z)`
- luminosity distance `D_L(z)`
- angular diameter distance `D_A(z)`
- distance modulus

Numerical integration uses `np.trapezoid`.

## Template Structure

The nested standard limit is obtained with:

```text
beta_branch = 0
```

The branch term preserves local `H0` because the tested branch template satisfies:

```text
q_branch(0) = 0
```

For nonnegative redshift and positive `gamma_branch`, the tested template remains bounded in the implemented numerical range.

## Current Synthetic Validation Results

| Diagnostic | Result |
|---|---:|
| Truth `beta_branch` | 0.18 |
| Recovered `beta_branch` | 0.20 |
| Truth `gamma_branch` | 1.55 |
| Recovered `gamma_branch` | 1.40 |
| ASH chi2 on ASH synthetic | 36.6260144553 |
| Nested baseline chi2 on ASH synthetic | 1341.4406608794 |
| Matched random null chi2 on ASH synthetic | 316.2743177504 |
| Delta AIC, nested baseline minus ASH | 1300.8146464241 |
| Delta AIC, random null minus ASH | 279.6483032950 |

## Acceptance Checks

The validation summary reports all current pass 003 checks as true:

| Check | Status |
|---|---|
| Recovers `beta_branch` within `0.03` | true |
| Recovers `gamma_branch` within `0.30` | true |
| Beats nested baseline on ASH synthetic data | true |
| Beats matched random null on ASH synthetic data | true |
| Does not force nonzero beta on nested synthetic data | true |
| Posterior standard deviation is positive | true |
| 384-to-768 grid convergence passes | true |

## Posterior Grid Summary

| Quantity | 16th | 50th | 84th |
|---|---:|---:|---:|
| `beta_branch` | 0.16 | 0.195 | 0.23 |
| `gamma_branch` | 1.20 | 1.45 | 1.85 |

The grid posterior is diagnostic only. It is not a production Bayesian inference result.

## Validation Pipeline

```mermaid
flowchart TD
    A["Fixed synthetic truth"] --> B["Emit H(z) and supernova-like samples"]
    B --> C["Fit ASH bridge grid"]
    B --> D["Fit nested baseline"]
    B --> E["Fit matched smooth random null"]
    C --> F["Recovery, information criteria, posterior grid"]
    D --> F
    E --> F
    F --> G["Blocker report and scientific boundary"]
```

## Evidence Files

| Path | Purpose |
|---|---|
| `src/ash_model/background_bridge.py` | Bridge implementation |
| `tests/test_background_bridge_remediation.py` | Unit and regression tests |
| `tools/run_background_bridge_validation.py` | Validation command |
| `validation/background_bridge/pass_003/outputs/validation_summary.json` | Current summary |
| `validation/background_bridge/pass_003/blockers.json` | Remaining blockers |
| `docs/ash-cosmology/background-bridge/pass-003/SCIENTIFIC_STATUS.md` | Claim boundary |

## Reproduce

```bash
python tools/run_background_bridge_validation.py
python -m pytest tests/test_background_bridge_remediation.py -q
```

## Remaining Blockers

- External likelihood adapters are not implemented.
- BAO, SNe, CMB, matter-power, and perturbation likelihoods are not implemented.
- A branch amplitude law deriving `gamma_branch` is not supplied.
- A full stress-energy tensor or equation of state is not derived.
- A continuum-limit geometry theorem is not supplied.
- No locked prospective prediction is created.

## Boundary

Pass 003 is synthetic validation and numerical diagnostics only. It does not claim external observational validation.

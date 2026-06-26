# Validation and Data Audit

This page records how to audit the repository before relying on a claim. The audit path separates finite proof checks, deterministic artifact checks, tests, language gates, and research blockers.

## Current Command Set

```bash
python -m pip install -e ".[dev]"
python tools/generate_artifacts.py
python tools/build_manuscript.py
python tools/run_proof_suite.py
python -m pytest
python tools/verify_repository.py
python docs/ash-physics-validation/scripts/check_claim_language.py .
python docs/ash-physics-validation/scripts/check_sensitive_language.py .
python docs/ash-physics-validation/scripts/run_repository_gate.py .
python tools/validate_json_assets.py .
python tools/check_generated_outputs.py . --include-manuscript
python tools/audit_live_repository_readiness.py .
python -m compileall -q simulation.py src tools scripts docs/ash-physics-validation/scripts
git diff --check
```

## Test Suite Snapshot

The current merged repository collects 104 test items across 17 test files. The suite includes finite algebra, mapping, simulation, finite-observer physics, empirical bridge contracts, standard-baseline mechanics, prediction-ledger mechanics, sector mixing, background bridge remediation, repository claims, repository integrity, and contributor identity checks.

## Audit Matrix

| Audit area | Command or file | What it verifies |
|---|---|---|
| Artifact generation | `tools/generate_artifacts.py` | Data and figure outputs are reproducible |
| Manuscript inputs | `tools/build_manuscript.py` | Manuscript source-input manifest is current |
| Finite proof certificate | `tools/run_proof_suite.py` | Exact algebra and finite-observer checks |
| Tests | `python -m pytest` | Unit, regression, and repository tests |
| Repository gate | `tools/verify_repository.py` | Version, artifact, proof, and claim consistency |
| JSON assets | `tools/validate_json_assets.py` | Schema and parse checks |
| Generated-output drift | `tools/check_generated_outputs.py . --include-manuscript` | Artifact reproducibility against tracked files |
| Readiness audit | `tools/audit_live_repository_readiness.py .` | Repository readiness with science blockers preserved |

## Pass 003 Audit Result

`validation/background_bridge/pass_003/outputs/validation_summary.json` reports all acceptance checks true for synthetic recovery and numerical diagnostics. This result is scoped to synthetic data and does not include external datasets.

## Data Integrity Rules

- Prefer hash-bound repository files over copied summaries.
- Prefer current command output over older audit counts.
- Treat all physical and cosmological claims as bounded by the latest `SCIENTIFIC_STATUS.md` and readiness audit.
- Treat the prediction ledger as empty until a locked entry exists.
- Treat external validation as blocked until data products, covariance sources, and matched baselines are committed.

## Known Stale Surface

Some historical audit documents intentionally preserve older command outputs. Use them as history, not as the current test count, when newer merged tests exist.

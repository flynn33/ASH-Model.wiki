# Contributing Guidelines

Contributions should preserve the repository's finite proof discipline, deterministic evidence policy, and explicit scientific boundaries.

## Required Process

1. Read the relevant source files and adjacent tests before editing.
2. Keep changes scoped to the requested area.
3. Add or update tests when behavior changes.
4. Refresh generated artifacts when source outputs change.
5. Run the strongest practical verification commands.
6. Keep claim language aligned with evidence.

## Validation Commands

```bash
python -m pip install -e ".[dev]"
python tools/generate_artifacts.py
python tools/run_proof_suite.py
python -m pytest
python tools/verify_repository.py
git diff --check
```

Add area-specific checks when relevant:

| Area | Extra command |
|---|---|
| Sector mixing | `python tools/reproduce_sector_mixing.py --output-dir .` |
| Background bridge | `python tools/run_background_bridge_validation.py` |
| JSON assets | `python tools/validate_json_assets.py .` |
| Manuscript and figures | `python tools/check_generated_outputs.py . --include-manuscript` |

## Pull Request Metadata

A change summary should state:

- what changed;
- which files contain the implementation;
- which verification commands ran;
- what remains out of scope;
- whether science blockers remain open.

## Claim Policy

Do not upgrade scope in prose. A feature is implemented only when code, tests, and evidence files exist. A physical or cosmological claim is validated only when the external validation gates have passed.

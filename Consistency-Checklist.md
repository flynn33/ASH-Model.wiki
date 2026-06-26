# Consistency Checklist

Use this checklist before publishing documentation, wiki pages, evidence artifacts, or scientific claims.

## Repository State

- Confirm the current branch and commit.
- Confirm the repository version from `pyproject.toml`, `src/ash_model/__init__.py`, and `CITATION.cff`.
- Confirm the working tree is clean or that all changed files are intended.
- Confirm no unrelated artifacts are staged.

## Evidence Checks

- Run artifact generation if data or figures changed.
- Run the proof suite if code, proof, data, figures, or manuscript inputs changed.
- Run tests relevant to the changed area.
- Run repository verification and generated-output checks.
- Run JSON validation if schemas, manifests, or data files changed.

## Claim Checks

| Claim type | Required evidence |
|---|---|
| Finite code claim | Proof certificate and code tests |
| Mapping claim | Configuration conformance and pipeline tests |
| Physics-layer claim | `tests/test_physics.py` and proof certificate |
| Sector-mixing claim | `tests/test_sector_mixing.py` and sector proof note |
| Background-bridge claim | Pass 003 validation summary and tests |
| External cosmology claim | External data, likelihoods, baselines, and locked prediction evidence |

## Documentation Checks

- Keep synthetic diagnostics labeled as synthetic.
- Keep no-locked-prediction status visible until the ledger contains locked entries.
- Use current command output for test counts.
- Link claims to exact files.
- Do not present roadmap material as completed implementation.

## Final Review

```bash
git diff --check
python -m pytest --collect-only -q
rg -n "observational validation|empirical proof|locked prediction" README.md docs wiki theory phenomenology validation predictions proofs
```

The search command is a review aid. Read matches in context before deciding whether wording is valid.

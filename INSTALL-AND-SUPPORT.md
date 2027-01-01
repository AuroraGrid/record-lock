# RECORD LOCK — local reference validation and support

This guide documents local validation of the sanitized public reference repository. It does not authorize production testing or deployment. Only fictional schema/example material is supported by this guide; do not use restricted documents, production records, or credentials.

## Dependencies

The source repository's existing quality workflow specifies Python 3.12 and `jsonschema[format]>=4.23,<5`. Create an isolated disposable virtual environment if dependencies are not already available. Dependency installation requires an approved package source; do not use a paid service or access production.

```bash
python -m venv .venv
# activate the virtual environment for your OS
python -m pip install --disable-pip-version-check "jsonschema[format]>=4.23,<5"
python tests/validate_repository.py
```

Run from the checked-out repository root. The existing validator reads the synthetic example in `data/example-record-lock.json` and the schema in `schema/record-lock.schema.json`. The earlier independently executed accepted exact-source check and nine synthetic negative cases passed; this supplement does not represent a new hosted or production test. If package acquisition is blocked, stop rather than silently bypassing dependency or schema checks.

## Reproducibility and support

Record the exact commit, Python version, dependency versions, test process exit status and evidence scope. Refer to `docs/ARCHITECTURE.md`, `docs/CLAIM_SCHEMA.md`, and `SECURITY.md` in the source. Report only sanitized minimal evidence privately to the repository owner through its established reporting route. Do not include sensitive source documents, secrets or active vulnerabilities in public issues.

Deployment and production testing are out of scope. The existing public Vercel integration requires separate containment and approval before repository changes are promoted; this guide does not authorize publication of restricted material or production deployment.

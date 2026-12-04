# GHSA-9fqx-7xv3-gj58 remediation

Status: OPEN — backend deployment blocked pending verification.

Advisory: https://github.com/BaaRai/ARTEX/security/advisories/GHSA-9fqx-7xv3-gj58

Upstream identifies v0.7.1 as patched. This branch starts from the affected v0.7.0-derived English distribution. Branch creation is not remediation.

## Acceptance criteria

- [ ] Review upstream isolation changes and dependency provenance.
- [ ] Verify execution is isolated from panel credentials, database, transcripts and traffic captures.
- [ ] Verify task-specific disposable execution state with no shared writable home.
- [ ] Verify operator-controlled, default-deny network scope independent of model decisions.
- [ ] Verify missing isolation causes startup or execution to fail closed.
- [ ] Test with synthetic secrets and benign fixtures only; record results before deployment.

Keep existing English localization and default branch unchanged during review. Do not enable the operational backend until acceptance criteria are satisfied. Network isolation is defense in depth, not a substitute for task isolation.

# Repository instructions for coding agents

## Architecture governance

This repository is currently under a code freeze unless the user explicitly authorizes functional changes. Before changing behavior, read the relevant [ASRs](docs/asr/README.md), [ADRs](docs/adr/README.md), [journey specifications](docs/specs/README.md), and [architecture traceability matrix](docs/architecture-traceability.md).

- Treat identity, authorization, private-data projection, confirmation, FinCrime approval, policy integrity, ordering and idempotency boundaries as constraints. Documentation is not runtime enforcement; tests and code enforce only the invariants they actually check.
- Do not implement a proposed ADR as though it were accepted. Propose a new ADR, or supersede an existing one, for a material change to service boundaries, trust boundaries, persistence, policy authority, deployment topology or provider contracts.
- Update decision, requirement, journey and automated-test links in the same authorized change. Preserve superseded records.
- Reconcile records with executable behavior. Report conflicts instead of changing code to match documentation without explicit authorization.
- When functional changes are authorized, add or update focused tests for affected acceptance criteria and report the exact commands and results. Never infer production readiness, compliance, SLO achievement or historical approval from documentation or test existence.

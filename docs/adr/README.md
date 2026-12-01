# Architecture decision records

These ADRs retrospectively describe decisions visible in the implementation at Git commit `d5555858414a9fdcb3adcf393e31dece3dbb08d6`, recorded on 2026-12-01. They are evidence for maintainer review, not proof that a decision was approved before implementation.

## Lifecycle

- **Implemented — retrospective; pending maintainer review** describes observed code, not governance acceptance.
- A maintainer may change an ADR to **Proposed** or **Accepted** after review. Material architectural changes should add or supersede an ADR; do not rewrite history.
- **Deprecated** and **Superseded** records remain in the index and link to their successors.
- Implementation, tests and current configuration outrank stale prose. Record contradictions and revisit triggers.

## Index

| ID | Decision | Status |
| --- | --- | --- |
| [ADR-0001](0001-service-boundaries.md) | Separate channel, experience, agent and capability APIs | Implemented retrospective; review pending |
| [ADR-0002](0002-langgraph-orchestration.md) | LangGraph supervisor and specialist orchestration | Implemented retrospective; review pending |
| [ADR-0003](0003-deterministic-authority.md) | Deterministic controls retain operational authority | Implemented retrospective; review pending |
| [ADR-0004](0004-tool-catalogue.md) | Catalogue-driven MCP capabilities and admission | Implemented retrospective; review pending |
| [ADR-0005](0005-policy-retrieval.md) | Hybrid, versioned policy retrieval | Implemented retrospective; review pending |
| [ADR-0006](0006-policy-publication.md) | Separate policy publication from enforcement | Implemented retrospective; review pending |
| [ADR-0007](0007-model-privacy.md) | Privacy-safe model boundary | Implemented retrospective; review pending |
| [ADR-0008](0008-identity-delegation.md) | OIDC service identity and signed customer delegation | Implemented retrospective; review pending |
| [ADR-0009](0009-human-control.md) | Customer confirmation and FinCrime approval are separate gates | Implemented retrospective; review pending |
| [ADR-0010](0010-durable-workflows.md) | Owner-scoped SQLite workflow durability | Implemented retrospective; review pending |
| [ADR-0011](0011-idempotent-replay.md) | Idempotent writes and reviewed replay | Implemented retrospective; review pending |
| [ADR-0012](0012-provider-adapters.md) | Provider and infrastructure ports | Implemented retrospective; review pending |
| [ADR-0013](0013-single-vm-deployment.md) | Docker Compose deployment on one Azure VM | Implemented retrospective; review pending |
| [ADR-0014](0014-observability-health.md) | Structured diagnostics and health checks | Implemented retrospective; review pending |
| [ADR-0015](0015-concurrency-control.md) | Process-local serialized workflow mutation | Implemented retrospective; review pending |

See the [ASR index](../asr/README.md), [journey specifications](../specs/README.md), and [traceability matrix](../architecture-traceability.md).

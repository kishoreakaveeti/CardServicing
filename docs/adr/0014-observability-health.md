# ADR-0014: Emit structured privacy-aware diagnostics and explicit health

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-010](../asr/010-operability.md), [ASR-013](../asr/013-cost-control.md)
- Supersedes / superseded by: None

## Context and problem

Operators need service, workflow and model-usage evidence without exporting request bodies or private inputs.

## Decision drivers

Allowlisted fields/events, correlation, bounded sink failure, liveness/readiness and token/call visibility.

## Considered options

Unstructured full logging, no telemetry, and the observed allowlisted diagnostic adapters were compared retrospectively.

## Decision and boundaries

HTTP middleware emits synthetic trace records with correlation IDs, routes, status and duration. Explicit agent events and model token counters use allowlisted fields. Sinks are null/stdout/Mongo/Azure Blob with bounded failure. Health endpoints and Compose dependency checks distinguish liveness/readiness where implemented.

## Rationale (documented or inferred)

See [health checks](../health-checks.md). The code uses custom trace-shaped events; complete OpenTelemetry propagation, exporters, dashboards, alerts and Splunk integration are not verified.

## Consequences (positive, negative, risks)

Basic diagnosis and cost signals exist while sink outages do not block banking. Cross-service trace completeness and operational alerting remain gaps.

## Implementation evidence

- [`instrument`, `DiagnosticHandler`, `emit_agent_trace`](../../src/card_chat/observability.py).
- [`AzureBlobTelemetry`, `MongoTelemetry`, field allowlist](../../src/card_servicing/telemetry.py).
- Agent usage counters in [`Conversation` and execution flow](../../src/card_chat/main.py), plus [Compose health checks](../../compose.yaml).

## Verification

Current run: Not run. Coverage inspected: [`test_mongo_service_events_and_routes_are_redacted`](../../tests/test_service_observability.py), [`test_blob_failure_is_bounded_and_redacts`](../../tests/test_blob_telemetry.py), and [`test_storage_failure_returns_sanitized_503_and_keeps_liveness`](../../tests/test_health.py).

## Limitations and revisit triggers

Revisit for formal tracing standards, alerting/SLOs, sink retention, multi-service correlation tests or new sensitive fields.

# ASR-010: Privacy-aware operability

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Operability / security
- Priority: Proposed high; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Health and structured diagnostics must support failure diagnosis without exporting private inputs; telemetry sink failure must not fail a banking mutation.

## Quality attribute scenario
- Source: Operator or telemetry outage
- Stimulus: Health probe, workflow failure or sink unavailability
- Environment: Running services
- Artifact: Health endpoints and diagnostic adapters
- Response: Return bounded health state; emit/fallback using allowlisted fields; preserve domain operation
- Response measure: No credential/private input in emitted record; sink outage does not change mutation result

## Acceptance criteria

Given a telemetry sink failure during a valid write, when the write commits, then the response/replay remains correct and diagnostic fallback contains no supplied secret.

## Related ADRs

[ADR-0013](../adr/0013-single-vm-deployment.md), [ADR-0014](../adr/0014-observability-health.md).

## Implementation and test evidence

[`instrument`](../../src/card_chat/observability.py), [`AzureBlobTelemetry`](../../src/card_servicing/telemetry.py); [`test_blob_outage_preserves_sqlite_creation_and_replay`](../../tests/test_blob_telemetry.py), [`test_mongo_failure_does_not_fail_http_or_echo_credentials`](../../tests/test_service_observability.py), [`test_readiness_requires_lifespan_and_supports_memory_store`](../../tests/test_health.py).

## Gaps, assumptions and open questions

End-to-end trace correlation, dashboards, alerts, retention and Splunk integration are unverified.

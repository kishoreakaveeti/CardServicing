# ASR-011: Repeatable bounded deployment

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Deployability
- Priority: Proposed high; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Local/cloud container configuration and policy ingestion must be reproducible and fail when mandatory dependencies or policy indexes are unavailable.

## Quality attribute scenario
- Source: Operator
- Stimulus: Starts or deploys the documented stack
- Environment: Local Compose or single Azure VM
- Artifact: Scripts, Compose, health checks and ingestion pipeline
- Response: Configure identities/storage, ingest policy, wait for bounded readiness, expose healthy services
- Response measure: Required health checks pass or deployment stops with a failure

## Acceptance criteria

Given valid documented configuration, when startup runs, then mandatory dependencies and policy index become ready before customer traffic; otherwise startup fails rather than silently degrading restricted policy paths.

## Related ADRs

[ADR-0005](../adr/0005-policy-retrieval.md), [ADR-0013](../adr/0013-single-vm-deployment.md).

## Implementation and test evidence

[Compose](../../compose.yaml), [Azure Compose](../../compose.azure.yaml), [`wait_for_dependencies`](../../src/card_servicing/startup.py); [`test_azure_compose_service_boundaries_and_private_storage`](../../tests/test_cloud_compose.py), [`test_dependency_deadline_is_bounded`](../../tests/test_cloud_startup.py).

## Gaps, assumptions and open questions

No uninterrupted-deployment guarantee. Live Azure provisioning, public TLS, managed identity/Blob and restore rehearsal remain documented gates in [`VALIDATION.md`](../../infra/azure/VALIDATION.md).

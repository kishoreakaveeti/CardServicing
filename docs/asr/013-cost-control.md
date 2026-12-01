# ASR-013: Observable and controllable operating cost

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Cost efficiency / operability
- Priority: Proposed medium; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Model call/token usage must be observable; credential-free stub mode and explicit VM stop/destroy controls must be available without implying automated budget teardown.

## Quality attribute scenario
- Source: Operator or model workflow
- Stimulus: Model invocation or decision to suspend/remove the demo
- Environment: Local or Azure demo
- Artifact: Provider metrics, telemetry and Azure scripts
- Response: Record bounded usage; support stub mode; stop/deallocate or explicitly destroy owned resources
- Response measure: Usage fields emitted when provider reports them; teardown acts only on confirmed owned scope

## Acceptance criteria

Given a model call, when it completes/fails, then call and available token fields are emitted without private input; given explicit destroy, ownership/confirmation checks precede deletion.

## Related ADRs

[ADR-0012](../adr/0012-provider-adapters.md), [ADR-0013](../adr/0013-single-vm-deployment.md), [ADR-0014](../adr/0014-observability-health.md).

## Implementation and test evidence

[`AnthropicModel` usage metrics and `StubModel`](../../src/card_chat/provider.py), [`destroy.ps1`](../../infra/azure/destroy.ps1); [`test_actual_anthropic_payload_allowlists_all_sources`](../../tests/test_model_privacy.py), [`test_destroy_safety_with_mocked_azure`](../../tests/test_azure_automation.py).

## Gaps, assumptions and open questions

No budget-triggered deletion is configured; [Azure operations](../../AZURE_DEPLOYMENT.md) explicitly says it was cancelled. No cost ceiling or alert is accepted.

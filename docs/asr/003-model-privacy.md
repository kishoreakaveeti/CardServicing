# ASR-003: Model privacy

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Security / privacy
- Priority: Proposed critical; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Raw supplied private fields and credentials must not appear in serialized model payloads; opaque references must be scoped and revalidated before resolution.

## Quality attribute scenario
- Source: Customer input, structured form or stored workflow
- Stimulus: Contains a private identifier or credential
- Environment: Any model invocation path
- Artifact: Model-context projection and provider adapter
- Response: Omit/mask/tokenize and fail closed on outbound leakage
- Response measure: Serialized payload contains no raw supplied value

## Acceptance criteria

Given a private field submitted through the form, when a model call is built, then only its permitted scoped reference or masked representation appears, and cross-owner/conversation reuse fails.

## Related ADRs

[ADR-0007](../adr/0007-model-privacy.md), [ADR-0008](../adr/0008-identity-delegation.md), [ADR-0012](../adr/0012-provider-adapters.md).

## Implementation and test evidence

[`PIIGateway`](../../src/card_chat/pii/gateway.py), [`build_context`](../../src/card_chat/model_context.py), [`resolve`](../../src/card_chat/private_inputs.py); [`test_actual_anthropic_payload_allowlists_all_sources`](../../tests/test_model_privacy.py), [`test_token_vault_session_and_customer_isolation`](../../tests/test_pii_gateway.py).

## Gaps, assumptions and open questions

Presidio/regex coverage is not comprehensive DLP; default vault state is process-local and stored SQLite privacy requires a separate threat assessment.

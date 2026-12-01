# As-built journey: Confirmation and replay

- Baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6` (2026-12-01)
- Status: Implemented behavior reconstructed from code; maintainer review pending

## Scope and actors

Customer review, confirmation, durable submission and retry for catalogue mutations. Actors are customer, Experience/BFF, agent, MCP and capability API.

## Preconditions

The caller owns the conversation; the action is catalogue/permission eligible; structured private values have valid owner/conversation/tool/field bindings.

## Normal flow

1. A model or explicit UI action proposes a tool but executes nothing.
2. Structured input resolves scoped references, rechecks permissions/trusted fields and creates a masked review bound to the proposal.
3. Customer submits the current review token. The agent durably records the operation and request hash before returning asynchronous acceptance.
4. Trusted execution forwards the same reviewed arguments and downstream key. Completion is journalled; retries return the stored result.

## Alternative and error flows

- Rejection cancels the action. A stale/mismatched review, changed permission/selection or different payload under a reused key is rejected.
- An uncertain downstream outcome keeps the submission locked to its key until a safe retry resolves it.
- On supported restart, pending jobs recover and revalidate persisted delegation/owner.

## Security and privacy invariants

The model never supplies raw private arguments. Exact reviewed payload and current authorization are required. Operation lookup is owner-scoped; private pastes are replaced with a safe notice rather than journalled.

## Contracts and implementation

[`Confirmation`, `StructuredInput`, `Operation`](../../src/card_chat/contracts.py); [`bind`/`resolve`/`authorise`](../../src/card_chat/private_inputs.py); agent `submit`, `confirm`, `run_operation` in [`create_app`](../../src/card_chat/main.py); [`Journal`](../../src/card_chat/durable.py).

## Acceptance tests

[`test_conversation_confirmation_and_retry`](../../tests/test_chat.py), [`test_review_and_uncertain_key_survive_restart`](../../tests/test_http_services.py), [`test_private_pastes_make_zero_calls_and_are_not_journalled`](../../tests/test_model_privacy.py). Current documentation run: Not run.

## Related architecture

[ASR-002](../asr/002-identity-isolation.md), [ASR-003](../asr/003-model-privacy.md), [ASR-006](../asr/006-recovery.md), [ASR-007](../asr/007-replay-safety.md); [ADR-0007](../adr/0007-model-privacy.md), [ADR-0010](../adr/0010-durable-workflows.md), [ADR-0011](../adr/0011-idempotent-replay.md).

## Proposed future state

Specify review/key expiry and migrate coordination before multiple agent workers or replicas.

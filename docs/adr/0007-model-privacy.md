# ADR-0007: Project a privacy-safe model boundary

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-003](../asr/003-model-privacy.md), [ASR-010](../asr/010-operability.md)
- Supersedes / superseded by: None

## Context and problem

Private banking values and credentials must not enter model payloads while trusted execution still needs exact arguments.

## Decision drivers

Explicit projection, scoped references, fail-closed outbound checks, bounded history and trusted structured input.

## Considered options

Raw context, irreversible redaction only, and the observed scoped token/reference approach were compared retrospectively.

## Decision and boundaries

Presidio plus custom recognizers sanitizes inbound text; secrets are omitted, some PII is masked, and permitted identifiers become scoped tokens. Model schemas expose private fields only as opaque references. Resolution checks owner, conversation, tool and field before authorization/execution. The provider verifies outbound payloads.

## Rationale (documented or inferred)

Directly documented in [model privacy](../model-privacy.md); exact projections are verified in code.

## Consequences (positive, negative, risks)

Model context excludes raw structured private fields. Recognition can have false positives/negatives; the default in-memory vault is process-local, and this is not comprehensive DLP or a production-grade secret vault.

## Implementation evidence

- [`PIIGateway.sanitize_input`/`verify_outbound`](../../src/card_chat/pii/gateway.py), [`InMemoryTokenVault`](../../src/card_chat/pii/vault.py), and [custom recognizers](../../src/card_chat/pii/recognizers.py).
- [`tools_for_model`/`build_context`](../../src/card_chat/model_context.py) and [`bind`/`resolve`/`authorise`](../../src/card_chat/private_inputs.py).
- [`AnthropicModel.turn`](../../src/card_chat/provider.py) applies the outbound gate.

## Verification

Current run: Not run. Coverage inspected: [`test_actual_anthropic_payload_allowlists_all_sources`](../../tests/test_model_privacy.py), [`test_private_pastes_make_zero_calls_and_are_not_journalled`](../../tests/test_model_privacy.py), and [`test_pii_gateway_verify_outbound_fail_closed`](../../tests/test_pii_gateway.py).

## Limitations and revisit triggers

Revisit for multi-replica vaulting, new model payload paths, new PII classes, or persisted model context.

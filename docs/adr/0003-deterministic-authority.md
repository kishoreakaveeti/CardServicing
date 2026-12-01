# ADR-0003: Keep operational authority in deterministic controls

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-001](../asr/001-policy-safety.md), [ASR-005](../asr/005-human-control.md), [ASR-008](../asr/008-policy-integrity.md), [ASR-014](../asr/014-ordered-workflow.md)
- Supersedes / superseded by: None

## Context and problem

Probabilistic intent and recommendations cannot authorize regulated-style mutations.

## Decision drivers

Fail-closed policy enforcement, ownership validation, reviewed arguments, and explainable separation of recommendation from execution.

## Considered options

Unrestricted model-directed execution has unacceptable authorization risk; a fully rule-driven conversation is less flexible; the observed design constrains model proposals with independent application and domain controls. These are analytical alternatives, not a documented historical vote.

## Decision and boundaries

Model results are `CustomerReply` or `ProposedToolCall`, never execution. Application layers validate catalogue eligibility, references, permissions, review state, evidence and ordering. Cards revalidates ownership, card state, geographic version/hash and FinCrime approval at mutation time. Retrieval grounds recommendations but does not grant authority.

## Rationale (documented or inferred)

Directly documented in [architecture](../architecture.md) and [live policy runtime](../live-policy-runtime.md); placement of individual checks is verified in code.

## Consequences (positive, negative, risks)

Incorrect model output cannot by itself mutate state. Rules and validation paths are more complex, and not every check lives in the domain API.

## Implementation evidence

- [`ProposedToolCall`](../../src/card_chat/turns.py), [`PolicyEvaluator`](../../src/card_chat/policy/evaluator.py), and [`GroundedPolicyEvaluator`](../../src/card_chat/policy/adapters/evaluator.py).
- [`private_inputs.authorise`](../../src/card_chat/private_inputs.py), agent `confirm`/`execute` flow in [`create_app`](../../src/card_chat/main.py), and [`BankingService.geographic_authorization` / `replace_card`](../../src/card_servicing/banking.py).

## Verification

Current run: Not run. Coverage inspected: [`test_bad_model_recommendations_never_trigger_or_rewrite_banking_action`](../../tests/test_policy_recommendations.py), [`test_deterministic_guard_rejects`](../../tests/test_policy_planning.py), and [`test_domain_boundary_denies_and_keeps_idempotency`](../../tests/test_geographic_replacement.py).

## Limitations and revisit triggers

Some orchestration policy remains application-side. Revisit whenever a new mutation, model pathway, or authorization source is added.

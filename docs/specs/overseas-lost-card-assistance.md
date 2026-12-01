# As-built journey: Overseas lost-card assistance

- Baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6` (2026-12-01)
- Status: Implemented demonstration behavior; maintainer review pending

## Scope and actors

Conversation requesting help for a lost/stolen card overseas, including real card blocking plus policy-grounded simulated assistance checks. Actors are customer, supervisor/model, policy retriever/evaluator, FinCrime specialist and trusted executor.

## Preconditions

Outbound privacy gateway, approved `POL-005`, strict policy index and eligible `block_card` capability are available. Customer selects the card through the secure form.

## Normal flow

1. Deterministic trigger recognizes overseas lost/stolen assistance and asks the model only for a safe semantic policy query.
2. Runtime retrieves complete mandatory `POL-005` plus bounded semantic passages and pins version/content hash.
3. The model proposes an ordered plan constrained to `block_card`, synthetic digital-card/cash checks and human handoff; deterministic validation checks exact evidence, quotes and ordering.
4. Customer confirms the real block operation. Only after verified blocking, the app revalidates policy and performs configured synthetic availability checks.
5. Response states trusted results and that no funds, digital card or support case was actually created.

## Alternative and error flows

Missing/stale/conflicting evidence or invalid model structure stops assistance and advises a separate protective block request. Block failure stops later actions. Policy change after confirmation stops further assistance without undoing a successful block.

## Security and privacy invariants

Search vocabulary and payloads are privacy-gated. Policy text is untrusted reference data. The model cannot execute tools or claim real digital issuance/cash disbursement. Account freezing is prohibited.

## Contracts and implementation

[`needs_policy_planning`, `retrieve_for_plan`, `propose_plan`, `complete_assistance`](../../src/card_chat/policy/planning.py); [`GroundedPolicyEvaluator.validate_assistance_plan`](../../src/card_chat/policy/adapters/evaluator.py); [POL-005](../../policies/POL-005-overseas-lost-card.md). Detailed architecture: [policy-grounded next steps](../policy-grounded-next-steps.md).

## Acceptance tests

[`test_query_passages_plan_and_completed_results`](../../tests/test_policy_planning.py), [`test_missing_policy_and_retrieval_gate`](../../tests/test_policy_planning.py), [`test_stale_content_stops_assistance_without_losing_block_success`](../../tests/test_policy_planning.py). Current documentation run: Not run.

## Related architecture

[ASR-001](../asr/001-policy-safety.md), [ASR-003](../asr/003-model-privacy.md), [ASR-014](../asr/014-ordered-workflow.md); [ADR-0003](../adr/0003-deterministic-authority.md), [ADR-0005](../adr/0005-policy-retrieval.md), [ADR-0007](../adr/0007-model-privacy.md).

## Proposed future state

Real digital-card, cash or support integrations require separate ADRs, authorization controls and tests; none are implemented here.

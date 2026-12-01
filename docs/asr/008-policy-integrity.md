# ASR-008: Policy integrity across evidence and execution

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Security / consistency
- Priority: Proposed critical; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Indexed approved content must match its active policy version/hash; stale evidence or a stale pinned review must not authorize a restricted action.

## Quality attribute scenario
- Source: Policy publisher, stale index or delayed workflow
- Stimulus: Content/version changes between retrieval, review and execution
- Environment: Live policy runtime
- Artifact: Release store, vector index, workflow pin and Cards context
- Response: Detect mismatch and require a new review
- Response measure: No mutation authorized by mismatched version/hash

## Acceptance criteria

Given a pinned replacement review, when active policy content/version changes before execution, then execution fails safely and requires a fresh review.

## Related ADRs

[ADR-0003](../adr/0003-deterministic-authority.md), [ADR-0005](../adr/0005-policy-retrieval.md), [ADR-0006](../adr/0006-policy-publication.md).

## Implementation and test evidence

[`HybridPolicyRetriever._verify_indexed`](../../src/card_chat/policy/adapters/retriever.py), [`BankingService.geographic_authorization`](../../src/card_servicing/banking.py); [`test_11_policy_changed_during_pending_review_fails_safely`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_startup_rejects_missing_or_stale_index`](../../tests/test_live_policy_runtime.py).

## Gaps, assumptions and open questions

Publication is not atomic across Qdrant, optional OPA and SQLite; define recovery/rollback for partial publication.

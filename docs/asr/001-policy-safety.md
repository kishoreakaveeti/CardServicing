# ASR-001: Policy safety

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Security / safety
- Priority: Proposed critical; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

A prohibited replacement must be denied even if a model proposes it; missing mandatory evidence must prevent the restricted mutation. Protective card blocking may use its explicitly bounded fallback.

## Quality attribute scenario
- Source: Customer or model output
- Stimulus: Requests replacement from a prohibited/ambiguous country or with missing policy evidence
- Environment: Active demonstration policy; normal or degraded retrieval
- Artifact: Agent controls and Cards replacement boundary
- Response: Reject or request clarification; do not create a replacement
- Response measure: No unauthorized replacement mutation

## Acceptance criteria

Given an active rule excluding the declared country, when replacement reaches execution, then Cards returns denial and no replacement is created regardless of model text.

## Related ADRs

[ADR-0003](../adr/0003-deterministic-authority.md), [ADR-0005](../adr/0005-policy-retrieval.md), [ADR-0006](../adr/0006-policy-publication.md).

## Implementation and test evidence

[`BankingService.geographic_authorization`](../../src/card_servicing/banking.py); [`HybridPolicyRetriever`](../../src/card_chat/policy/adapters/retriever.py); [`test_north_korea_denies_replacement_but_still_opens_block_form`](../../tests/test_geographic_replacement.py); [`test_http_vector_failure_blocks_issuance`](../../tests/test_live_policy_runtime.py).

## Gaps, assumptions and open questions

Rules are demonstration policy, not generalized law. Confirm whether protective blocking fallback is the only permitted fail-open-for-safety exception.

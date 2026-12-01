# ASR-002: Identity isolation

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Security
- Priority: Proposed critical; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

One customer must not read, resume or mutate another customer's conversation, operation, account or card.

## Quality attribute scenario
- Source: Authenticated customer or calling service
- Stimulus: Supplies another owner's identifier or stale delegation
- Environment: Normal operation or restart recovery
- Artifact: Experience, agent journal, MCP and domain APIs
- Response: Reject without disclosing the resource
- Response measure: No cross-owner read or mutation

## Acceptance criteria

Given customer A's resource, when customer B addresses it, then the operation is rejected and its state is unchanged.

## Related ADRs

[ADR-0001](../adr/0001-service-boundaries.md), [ADR-0008](../adr/0008-identity-delegation.md), [ADR-0010](../adr/0010-durable-workflows.md).

## Implementation and test evidence

[`Security.protect`](../../src/card_chat/security.py), owner-qualified journal access in [`create_app`](../../src/card_chat/main.py), [`BankingService.owns`](../../src/card_servicing/banking.py); [`test_unauthorized_and_cross_session_access`](../../tests/test_compound_resumable_workflow.py), [`test_cards_enforces_customer_account`](../../tests/test_http_services.py).

## Gaps, assumptions and open questions

The local insecure mode intentionally bypasses production identity. Define delegation expiry behavior for long-lived staff approvals.

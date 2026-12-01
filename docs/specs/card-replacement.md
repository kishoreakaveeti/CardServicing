# As-built journey: Card replacement

- Baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6` (2026-12-01)
- Status: Implemented behavior reconstructed from code; maintainer review pending

## Scope and actors

Replacement of a simulated lost/stolen/compromised card. Actors are the authenticated customer, Experience/BFF, agent/MCP, Cards API, policy runtime, and—when required—FinCrime analyst.

## Preconditions

- Customer delegation is valid and the selected card belongs to the customer.
- The card is blocked; only a blocked/compromised card is eligible.
- A fresh explicit country declaration has produced a version/hash-bound replacement context.
- The customer reviews the exact masked action; applicable FinCrime approval is separately obtained.

## Normal flow

1. The customer selects a blocked card through the secure form and explicitly declares/confirm current country.
2. The application retrieves/evaluates active geographic policy and prepares a reviewed `replace_card` proposal.
3. Domestic allowed (`AU` under current rules) proceeds after customer confirmation. Permitted overseas is submitted as a FinCrime case and remains pending.
4. At execution, Cards revalidates ownership, blocked state, context revision, policy version/hash and required approval.
5. `replace_idempotent` issues at most one replacement for the scoped key and leaves the old card blocked.

## Alternative and error flows

- Missing/ambiguous country requests clarification. Current excluded country `KP` denies replacement but does not prevent the separate protective block action.
- Policy/index unavailability, changed policy/context, stale card selection or changed ownership stops replacement and requires review.
- Staff rejection creates no replacement. Same-key replay returns the prior result; changed payload conflicts.

## Security and privacy invariants

Model output cannot authorize replacement. Card/account values use scoped references; delegation and domain ownership are rechecked. Customer confirmation is not FinCrime approval, and approval cannot override a hard denial.

## Contracts and implementation

Catalogue [`replace_card`](../../src/card_chat/tools.json); [`BankingService.declare_country`, `geographic_authorization`, `replace_card`](../../src/card_servicing/banking.py); [`CardStore.replace_idempotent`](../../src/card_servicing/store.py). Detailed evidence: [geographic demo](../geographic-replacement-policy-demo.md) and [FinCrime demo](../fincrime-human-approval-live-policy-demo.md).

## Acceptance tests

[`test_domain_boundary_denies_and_keeps_idempotency`](../../tests/test_geographic_replacement.py), [`test_2_new_zealand_customer_overseas_approval_workflow`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_11_policy_changed_during_pending_review_fails_safely`](../../tests/test_fincrime_hitl_and_dynamic_policy.py). Current documentation run: Not run.

## Related architecture

[ASR-001](../asr/001-policy-safety.md), [ASR-005](../asr/005-human-control.md), [ASR-007](../asr/007-replay-safety.md), [ASR-008](../asr/008-policy-integrity.md); [ADR-0003](../adr/0003-deterministic-authority.md), [ADR-0009](../adr/0009-human-control.md), [ADR-0011](../adr/0011-idempotent-replay.md).

## Proposed future state

Define case expiry/assignment and cross-store publication recovery before treating this as a production workflow.

# As-built journey: FinCrime approval

- Baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6` (2026-12-01)
- Status: Implemented demonstration behavior; maintainer review pending

## Scope and actors

Human review of replacement cases for current policy outcomes `REQUIRES_HUMAN_APPROVAL`. Actors are customer, policy evaluator, agent/case store, FinCrime analyst and Cards API.

## Preconditions

Customer has confirmed a reviewed replacement; the declared country is eligible but requires review; case data is bound to customer/account/card/country and policy evidence.

## Normal flow

1. The agent creates/reuses a pending `FinCrimeCase` for the owner/thread/card/country and returns pending status without replacement.
2. An analyst approves through the FinCrime case endpoint with a reason.
3. Resume logic revalidates case state and authoritative Cards ownership/blocked target, then sends case-bound replacement context.
4. Cards re-evaluates current geographic policy and idempotently replaces the card; case/audit records completion.

## Alternative and error flows

- Rejection marks the case rejected and creates no replacement.
- Changed policy, ownership or card target fails safely. A failed approved execution can use the explicit retry path with the same case-bound key.
- Hard denial is not eligible for analyst override.

## Security and privacy invariants

Customer confirmation and analyst approval are distinct. The case store masks identifiers in views/audit where implemented. Approved execution uses service identity plus case-bound headers; Cards remains authoritative.

## Contracts and implementation

[`FinCrimeCaseStore`](../../src/fincrime_servicing/cases.py); approval/rejection/retry and `submit_replacement_for_fincrime` in [`create_app`](../../src/card_chat/main.py); [`BankingService.resolve_approved_replacement_card`](../../src/card_servicing/banking.py). Detailed demo: [FinCrime approval](../fincrime-human-approval-live-policy-demo.md).

## Acceptance tests

[`test_2_new_zealand_customer_overseas_approval_workflow`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_3_new_zealand_rejection_workflow`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_10_security_duplicate_execution_prevention`](../../tests/test_fincrime_hitl_and_dynamic_policy.py). Current documentation run: Not run.

## Related architecture

[ASR-005](../asr/005-human-control.md), [ASR-006](../asr/006-recovery.md), [ASR-008](../asr/008-policy-integrity.md); [ADR-0009](../adr/0009-human-control.md), [ADR-0010](../adr/0010-durable-workflows.md).

## Proposed future state

Define analyst RBAC/assignment, segregation of duties, expiry, escalation and operational service levels.

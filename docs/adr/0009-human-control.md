# ADR-0009: Separate customer confirmation from FinCrime approval

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-005](../asr/005-human-control.md), [ASR-014](../asr/014-ordered-workflow.md)
- Supersedes / superseded by: None

## Context and problem

Customer consent to exact mutation details does not satisfy an independent geographic-risk review.

## Decision drivers

Exact-payload review, cancellation, policy-dependent staff approval, denial enforcement and resumability.

## Considered options

No review, a single combined approval, and separate customer/staff gates were compared retrospectively.

## Decision and boundaries

Catalogue mutations require a customer review token and explicit confirmation. Geographic decisions can additionally create a persisted FinCrime case. Staff approval resumes replacement using the case-bound customer/account/card/policy data; rejection prevents replacement. A hard geographic denial cannot be overridden by approval.

## Rationale (documented or inferred)

The two controls serve different actors and are independently implemented. See [FinCrime demo](../fincrime-human-approval-live-policy-demo.md).

## Consequences (positive, negative, risks)

Sensitive operations remain pending until the applicable actor decides. Reviews/cases can become stale and need revalidation; operational queues are introduced.

## Implementation evidence

- [`human_confirmation_node` and `fincrime_approval_node`](../../src/card_chat/orchestration/graph.py).
- Agent `confirm`, `submit_replacement_for_fincrime`, approval/rejection endpoints in [`create_app`](../../src/card_chat/main.py).
- [`FinCrimeCaseStore`](../../src/fincrime_servicing/cases.py) and domain revalidation in [`BankingService.geographic_authorization`](../../src/card_servicing/banking.py).

## Verification

Current run: Not run. Coverage inspected: [`test_2_new_zealand_customer_overseas_approval_workflow`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_3_new_zealand_rejection_workflow`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), and [`test_11_policy_changed_during_pending_review_fails_safely`](../../tests/test_fincrime_hitl_and_dynamic_policy.py).

## Limitations and revisit triggers

The demo analyst endpoints/default names are not evidence of enterprise RBAC workflow. Revisit for case assignment, segregation of duties, expiry or escalation.

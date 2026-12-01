# ASR-005: Human control for sensitive mutations

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Safety / security
- Priority: Proposed critical; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Sensitive mutations require customer review; eligible overseas replacement remains pending until applicable FinCrime approval, and rejection prevents replacement.

## Quality attribute scenario
- Source: Customer and FinCrime analyst
- Stimulus: Customer confirms reviewed mutation; policy requires staff review
- Environment: Active case and policy
- Artifact: Workflow checkpoint, case store and Cards API
- Response: Pause, record decision, revalidate, execute only after both gates
- Response measure: No replacement before required approvals; rejection creates none

## Acceptance criteria

Given an overseas permitted country requiring review, when the customer confirms but staff has not approved, then the case is pending and no replacement exists; when rejected, none is later created.

## Related ADRs

[ADR-0003](../adr/0003-deterministic-authority.md), [ADR-0009](../adr/0009-human-control.md), [ADR-0010](../adr/0010-durable-workflows.md).

## Implementation and test evidence

Confirmation/approval nodes in [`graph.py`](../../src/card_chat/orchestration/graph.py), [`FinCrimeCaseStore`](../../src/fincrime_servicing/cases.py); [`test_2_new_zealand_customer_overseas_approval_workflow`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_3_new_zealand_rejection_workflow`](../../tests/test_fincrime_hitl_and_dynamic_policy.py).

## Gaps, assumptions and open questions

Analyst role enforcement, case expiry and segregation of duties need explicit requirements.

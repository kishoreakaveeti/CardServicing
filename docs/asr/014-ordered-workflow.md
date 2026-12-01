# ASR-014: Ordered block-then-replace workflow

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Safety / consistency
- Priority: Proposed critical; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

In a combined lost-card workflow, replacement must not execute before successful block and all required policy/approval revalidation.

## Quality attribute scenario
- Source: Customer compound request
- Stimulus: Requests card block and replacement
- Environment: Normal, failure, restart or policy change
- Artifact: Supervisor action plan, confirmations and Cards boundary
- Response: Normalize plan to block first; stop continuation on block failure/cancellation; revalidate replacement
- Response measure: No replacement exists unless block succeeded and current controls authorize it

## Acceptance criteria

Given a compound block-and-replace request, when blocking fails or is cancelled, then replacement is not attempted; when blocking succeeds, replacement proceeds only after current geographic and human controls pass.

## Related ADRs

[ADR-0002](../adr/0002-langgraph-orchestration.md), [ADR-0003](../adr/0003-deterministic-authority.md), [ADR-0009](../adr/0009-human-control.md), [ADR-0011](../adr/0011-idempotent-replay.md).

## Implementation and test evidence

[`normalise_compound_intents`](../../src/card_chat/orchestration/supervisor.py), confirmation flow in [`graph.py`](../../src/card_chat/orchestration/graph.py); [`test_successful_block_and_replacement_workflow`](../../tests/test_compound_resumable_workflow.py), [`test_fincrime_blocking_fails`](../../tests/test_compound_resumable_workflow.py), [`test_http_combined_review_does_not_replace_after_failed_block`](../../tests/test_live_policy_runtime.py).

## Gaps, assumptions and open questions

Cross-service atomicity is not provided; define compensation if future workflows add mutations after replacement.

# ASR-007: Replay safety

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Reliability / consistency
- Priority: Proposed critical; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Repeated same-key/same-payload writes must not create a second card; a changed payload under the key must conflict.

## Quality attribute scenario
- Source: Client retry or uncertain network outcome
- Stimulus: Repeats a write request
- Environment: Concurrent or restart recovery
- Artifact: Agent operation journal and Cards store
- Response: Replay prior result or reject fingerprint mismatch
- Response measure: At most one domain creation for the scoped key/payload

## Acceptance criteria

Given a completed card write, when its exact key/payload is repeated, then the result is replayed without another card; when payload differs, then HTTP 409-style conflict occurs.

## Related ADRs

[ADR-0010](../adr/0010-durable-workflows.md), [ADR-0011](../adr/0011-idempotent-replay.md), [ADR-0015](../adr/0015-concurrency-control.md).

## Implementation and test evidence

[`CardStore.issue_idempotent`/`replace_idempotent`](../../src/card_servicing/store.py), [`fingerprint`](../../src/card_servicing/idempotency.py); [`test_conflict_and_concurrent_replay`](../../tests/test_idempotency.py), [`test_duplicate_confirmation_and_retry`](../../tests/test_compound_resumable_workflow.py).

## Gaps, assumptions and open questions

This is not distributed exactly-once delivery. Define key retention and scope for future shared stores.

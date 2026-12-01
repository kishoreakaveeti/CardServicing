# ASR-012: Safe concurrency with performance targets deferred

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Concurrency / performance
- Priority: Proposed high for correctness; quantitative priority TBD
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Overlapping workflow mutations must not corrupt review/state or duplicate writes. Throughput and latency targets require measurement before acceptance.

## Quality attribute scenario
- Source: Concurrent customer retries/requests
- Stimulus: Two operations overlap on workflow or idempotency key
- Environment: Current single-process agent and SQLite stores
- Artifact: Conversation state, operation journal and domain store
- Response: Serialize or transactionally conflict/replay
- Response measure: State remains valid and no duplicate mutation; latency/TPS target TBD

## Acceptance criteria

Given concurrent same-key writes, when both complete, then at most one domain creation occurs and both observe replay/conflict semantics rather than divergent state.

## Related ADRs

[ADR-0010](../adr/0010-durable-workflows.md), [ADR-0011](../adr/0011-idempotent-replay.md), [ADR-0015](../adr/0015-concurrency-control.md).

## Implementation and test evidence

`Conversation.lock`/`worker_lock` in [`main.py`](../../src/card_chat/main.py), SQLite locking in [`store.py`](../../src/card_servicing/store.py); [`test_conflict_and_concurrent_replay`](../../tests/test_idempotency.py), [`test_authenticated_async_dedup_and_ownership`](../../tests/test_http_services.py).

## Gaps, assumptions and open questions

No load results, SLO, multi-process lock or horizontal-scale design exists. Measure before changing worker/replica count.

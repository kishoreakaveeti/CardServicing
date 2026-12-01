# ADR-0015: Serialize agent workflow mutation in one process

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-007](../asr/007-replay-safety.md), [ASR-012](../asr/012-concurrency-performance.md), [ASR-014](../asr/014-ordered-workflow.md)
- Supersedes / superseded by: None

## Context and problem

Overlapping HTTP requests can race on conversation state, reviews and durable jobs.

## Decision drivers

Correct state transitions, simple recovery and safe SQLite access in the demo runtime.

## Considered options

Uncoordinated concurrency, per-conversation locks only, distributed locks, and observed per-conversation plus global process locks were compared retrospectively.

## Decision and boundaries

Each `Conversation` has an `asyncio.Lock`. `create_app` also creates a process-local `worker_lock`; `run_operation` serializes all durable job state/execution in that worker. Domain stores use thread locks and SQLite transactions for write integrity.

## Rationale (documented or inferred)

Serialization is a deliberate correctness boundary for the single-worker/single-host demo, inferred from comments and lock placement.

## Consequences (positive, negative, risks)

Overlapping mutations are controlled locally, but parallel capacity is intentionally restricted. It does not coordinate multiple processes or hosts and no throughput/latency target is established.

## Implementation evidence

- [`Conversation.lock`, `worker_lock`, `run_operation`](../../src/card_chat/main.py).
- [`BankingService.lock`](../../src/card_servicing/banking.py), [`CardStore`](../../src/card_servicing/store.py), and idempotency controls in [ADR-0011](0011-idempotent-replay.md).

## Verification

Current run: Not run. Coverage inspected: [`test_authenticated_async_dedup_and_ownership`](../../tests/test_http_services.py), [`test_conflict_and_concurrent_replay`](../../tests/test_idempotency.py), and [`test_duplicate_confirmation_and_retry`](../../tests/test_compound_resumable_workflow.py).

## Limitations and revisit triggers

Revisit before increasing worker count, adding replicas, introducing shared queues, or setting performance SLOs.

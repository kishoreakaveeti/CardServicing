# ADR-0011: Use idempotent writes and exact reviewed replay

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-007](../asr/007-replay-safety.md), [ASR-014](../asr/014-ordered-workflow.md)
- Supersedes / superseded by: None

## Context and problem

Retries, uncertain HTTP outcomes and compound workflows must not create duplicate cards or execute a changed payload under an old review/key.

## Decision drivers

Deterministic replay, payload conflict detection, durable intent and block-before-replace ordering.

## Considered options

At-least-once writes without keys, distributed exactly-once claims, and scoped idempotency journals were compared retrospectively.

## Decision and boundaries

The agent persists operation request hashes and reviewed submissions. MCP forwards downstream idempotency keys. Cards stores request fingerprints and replay results in SQLite transactions. Changed payloads under a used key conflict. Compound plans order block before replace and continue only after verified success/revalidation.

## Rationale (documented or inferred)

This limits retry effects across agent, HTTP and domain boundaries without claiming distributed exactly-once delivery.

## Consequences (positive, negative, risks)

Same-key/same-payload replay is stable; distinct key namespaces and uncertain cross-service outcomes still require careful handling.

## Implementation evidence

- [`fingerprint`/`IdempotencyConflict`](../../src/card_servicing/idempotency.py), [`CardStore.issue_idempotent`/`replace_idempotent`](../../src/card_servicing/store.py), and [`BankingService.issue`/`replace_card`](../../src/card_servicing/banking.py).
- [`Journal`](../../src/card_chat/durable.py), agent `submit`/`execute` in [`create_app`](../../src/card_chat/main.py), and MCP [`execute`](../../src/card_chat/mcp_server.py).

## Verification

Current run: Not run. Coverage inspected: [`test_conflict_and_concurrent_replay`](../../tests/test_idempotency.py), [`test_duplicate_confirmation_and_retry`](../../tests/test_compound_resumable_workflow.py), and [`test_review_and_uncertain_key_survive_restart`](../../tests/test_http_services.py).

## Limitations and revisit triggers

No distributed transaction or exactly-once guarantee. Revisit on asynchronous brokers, multiple writers or changes to key scope/retention.

# ADR-0010: Persist owner-scoped workflow state in SQLite

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-002](../asr/002-identity-isolation.md), [ASR-006](../asr/006-recovery.md), [ASR-012](../asr/012-concurrency-performance.md)
- Supersedes / superseded by: None

## Context and problem

Confirmation and approval pauses must survive request completion and selected process restarts without exposing one customer's workflow to another.

## Decision drivers

Durable acceptance, owner isolation, checkpoint resumption and simple demo operations.

## Considered options

In-memory state, a distributed workflow store, and local SQLite were compared retrospectively.

## Decision and boundaries

LangGraph checkpoints use `DurableSqliteSaver`. The agent journal persists conversations and operations keyed by owner/conversation/request. Signed delegation is reloaded and revalidated for recovered work. HTTP processing remains stateless with respect to in-flight request objects, while workflow data is local to a single host/volume.

## Rationale (documented or inferred)

SQLite supplies restart recovery without distributed infrastructure, consistent with the demo deployment.

## Consequences (positive, negative, risks)

Pending work can resume locally and owner checks are explicit. SQLite and process-local coordination do not provide distributed HA or multi-writer guarantees.

## Implementation evidence

- [`DurableSqliteSaver`](../../src/card_chat/orchestration/persistence.py) and [`Journal`](../../src/card_chat/durable.py).
- Agent `submit`, `run_operation`, `recover`, owner-qualified `operation` in [`create_app`](../../src/card_chat/main.py).
- `agent_data` volume in [Compose](../../compose.yaml).

## Verification

Current run: Not run. Coverage inspected: [`test_restart_and_resume_across_process`](../../tests/test_compound_resumable_workflow.py), [`test_unauthorized_and_cross_session_access`](../../tests/test_compound_resumable_workflow.py), and [`test_restart_replay_and_readable_fields`](../../tests/test_persistence.py).

## Limitations and revisit triggers

Revisit before multiple agent replicas, shared storage, disaster-recovery commitments or long-lived approval SLAs.

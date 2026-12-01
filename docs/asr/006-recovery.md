# ASR-006: Owner-scoped workflow recovery

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Reliability / recoverability
- Priority: Proposed high; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Supported persisted pending workflows must resume after process restart only under their original owner.

## Quality attribute scenario
- Source: Process restart or retrying customer
- Stimulus: A persisted operation/checkpoint is pending
- Environment: Same host and durable SQLite volume
- Artifact: Agent journal and LangGraph checkpoint store
- Response: Recover pending work, revalidate delegation, preserve owner isolation
- Response measure: Original owner can resume; other owners cannot

## Acceptance criteria

Given a persisted pending workflow, when the process restarts with its database, then recovery resumes it for the original owner without exposing it to another customer.

## Related ADRs

[ADR-0002](../adr/0002-langgraph-orchestration.md), [ADR-0009](../adr/0009-human-control.md), [ADR-0010](../adr/0010-durable-workflows.md).

## Implementation and test evidence

[`DurableSqliteSaver`](../../src/card_chat/orchestration/persistence.py), agent `recover`/`run_operation` in [`main.py`](../../src/card_chat/main.py); [`test_restart_and_resume_across_process`](../../tests/test_compound_resumable_workflow.py), [`test_accepted_running_job_recovers_after_restart`](../../tests/test_http_services.py).

## Gaps, assumptions and open questions

Scope excludes host/volume loss and distributed recovery. Establish RPO/RTO only after measurement and operational approval.

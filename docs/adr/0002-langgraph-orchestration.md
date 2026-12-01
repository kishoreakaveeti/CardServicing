# ADR-0002: Use bounded LangGraph supervisor and specialist orchestration

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown; LangGraph implementation appears in history on 2026-11-16
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-004](../asr/004-least-privilege.md), [ASR-006](../asr/006-recovery.md), [ASR-014](../asr/014-ordered-workflow.md)
- Supersedes / superseded by: None

## Context and problem

Compound requests span Cards and FinCrime ownership and may pause for customer or analyst input.

## Decision drivers

Explicit ownership, minimal handoffs, resumability and bounded loops.

## Considered options

A single unconstrained agent, a fixed non-agent workflow, and the observed supervisor/specialist graph were compared retrospectively.

## Decision and boundaries

`StateGraph` routes a typed `BankingWorkflowState` among supervisor, Cards, FinCrime, policy, confirmation and approval nodes. `AgentHandoff`/`HandoffResult` carry bounded facts. `MAX_SUPERVISOR_ITERATIONS = 5`; deterministic routing and fallbacks constrain model output.

## Rationale (documented or inferred)

The graph is documented in [LangGraph architecture](../langgraph-multi-agent-architecture.md). The rationale is inferred from typed contracts and domain-owner routing.

## Consequences (positive, negative, risks)

Compound workflows are explicit and resumable, at the cost of state-machine complexity and more transition cases.

## Implementation evidence

- [`create_banking_workflow`, confirmation and approval nodes](../../src/card_chat/orchestration/graph.py).
- [`SupervisorAgent`, `MAX_SUPERVISOR_ITERATIONS`, `get_target_agent_for_intent`](../../src/card_chat/orchestration/supervisor.py).
- [`CardsSpecialistNode`, `FinCrimeSpecialistNode`](../../src/card_chat/orchestration/specialists.py), [handoff contracts](../../src/card_chat/orchestration/contracts.py), and [state schema](../../src/card_chat/orchestration/state.py).

## Verification

Current run: Not run. Coverage inspected: [`test_bounded_reasoning_loop`](../../tests/test_multi_agent_orchestration.py), [`test_compound_request_planning_and_resumption`](../../tests/test_multi_agent_orchestration.py), and [`test_durable_sqlite_checkpoint_resumption`](../../tests/test_multi_agent_orchestration.py).

## Limitations and revisit triggers

This is not evidence of arbitrary autonomous agents. Revisit when adding specialists, changing loop limits, or replacing LangGraph/checkpoint semantics.

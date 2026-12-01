# ASR-004: Least-privilege tool access

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Security
- Priority: Proposed high; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

Unauthorized tools must be absent from model discovery and forbidden invocation must be rejected independently of model output.

## Quality attribute scenario
- Source: Model, specialist or caller
- Stimulus: Selects a tool outside permissions or specialist ownership
- Environment: Normal operation
- Artifact: Catalogue, gateway, MCP and downstream API
- Response: Filter discovery and reject invocation
- Response measure: Forbidden tool is not executed

## Acceptance criteria

Given a caller without the required permission/agent assignment, when it discovers or invokes the tool, then discovery excludes it and direct invocation returns a denial.

## Related ADRs

[ADR-0002](../adr/0002-langgraph-orchestration.md), [ADR-0004](../adr/0004-tool-catalogue.md), [ADR-0008](../adr/0008-identity-delegation.md).

## Implementation and test evidence

[`eligible`/`authorise`](../../src/card_chat/private_inputs.py), MCP [`call_tool`](../../src/card_chat/mcp_server.py), specialist filtering in [`specialists.py`](../../src/card_chat/orchestration/specialists.py); [`test_permissions_filter_individual_tools_before_the_model`](../../tests/test_model_privacy.py), [`test_supervisor_invalid_unauthorized_wrong_domain_intent`](../../tests/test_multi_agent_orchestration.py).

## Gaps, assumptions and open questions

The specialist filter has a permissive fallback without explicit policy. Decide whether deployed discovery must become deny-by-default.

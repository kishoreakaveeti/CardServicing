# ASR-009: Capability modifiability through contracts

- Status: Reconstructed; proposed for maintainer acceptance
- Quality attribute: Modifiability
- Priority: Proposed medium; maintainer to confirm
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Verification status: Not run

## Requirement and rationale

A supported HTTP operation should be exposable through OpenAPI/catalogue/ownership contracts without bespoke conversational routing where the generic flow supports it.

## Quality attribute scenario
- Source: Maintainer
- Stimulus: Adds a compatible read or reviewed-write capability
- Environment: Development
- Artifact: OpenAPI, `tools.json`, catalogue and specialist filters
- Response: Compile safe schema, expose only to assigned agent, use shared execution path
- Response measure: Catalogue contract tests pass without a new UI route for the generic case

## Acceptance criteria

Given a compatible OpenAPI operation and valid catalogue entry, when the catalogue compiles, then discovery and execution use the shared handler with required confirmation/admission controls.

## Related ADRs

[ADR-0001](../adr/0001-service-boundaries.md), [ADR-0002](../adr/0002-langgraph-orchestration.md), [ADR-0004](../adr/0004-tool-catalogue.md), [ADR-0012](../adr/0012-provider-adapters.md).

## Implementation and test evidence

[`compile_entry`](../../src/card_chat/catalogue.py), [`create_server`](../../src/card_chat/mcp_server.py); [`test_config_only_second_operation_real_mcp_http`](../../tests/test_tool_catalogue.py), [`test_read_without_confirmation_uses_same_handler`](../../tests/test_tool_catalogue.py).

## Gaps, assumptions and open questions

Complex policy/state transitions still require code. Define which catalogue changes require ADR/security review.

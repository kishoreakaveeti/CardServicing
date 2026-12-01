# ADR-0004: Drive MCP capabilities and admission from a catalogue

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-004](../asr/004-least-privilege.md), [ASR-009](../asr/009-modifiability.md)
- Supersedes / superseded by: None

## Context and problem

Model-safe discovery, agent ownership and HTTP execution need one constrained description without making discovery an authorization decision.

## Decision drivers

Schema reuse, explicit specialist ownership, least-privilege discovery and runtime revalidation.

## Considered options

Hard-coded tool wrappers, raw OpenAPI exposure, and the observed curated catalogue were compared retrospectively.

## Decision and boundaries

`tools.json` selects OpenAPI operations, confirmation, fields, permissions and owning agents. Compilation rejects unsafe paths/schemas. Gateway discovery is filtered, while MCP invocation independently checks service identity, customer permissions, caller-agent policy and downstream authorization.

## Rationale (documented or inferred)

See [tool catalogue](../tool-catalogue.md). Separation of discovery and admission is directly visible in the gateway/MCP code.

## Consequences (positive, negative, risks)

Capabilities can often be added declaratively, but catalogue/OpenAPI drift is a risk. `filter_tools_for_agent` has a documented permissive fallback when no explicit policy is supplied; deployed policy/configuration must therefore be reviewed.

## Implementation evidence

- [Tool catalogue](../../src/card_chat/tools.json), [`load_catalogue`/`compile_entry`](../../src/card_chat/catalogue.py), and [Cards OpenAPI](../cards.openapi.json).
- [`Gateway`](../../src/card_chat/gateway.py), [`get_agent_tools_policy` and `call_tool`](../../src/card_chat/mcp_server.py), and [`filter_tools_for_agent`](../../src/card_chat/orchestration/specialists.py).

## Verification

Current run: Not run. Coverage inspected: [`test_invalid_catalogue_fails_before_child_starts`](../../tests/test_tool_catalogue.py), [`test_path_values_cannot_change_destination_or_escape_prefix`](../../tests/test_tool_catalogue.py), and [`test_supervisor_restricted_tool_catalogue`](../../tests/test_multi_agent_orchestration.py).

## Limitations and revisit triggers

Catalogue discovery is not authorization. Revisit on OpenAPI changes, new agents, default-policy changes, or non-HTTP tools.

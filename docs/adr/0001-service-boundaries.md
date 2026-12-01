# ADR-0001: Separate channel, experience, agent and capability APIs

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown; boundaries are visible in Git history by 2026-11-15
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-002](../asr/002-identity-isolation.md), [ASR-009](../asr/009-modifiability.md), [ASR-011](../asr/011-deployability.md)
- Supersedes / superseded by: None

## Context and problem

Conversation, browser session handling and banking mutations have different trust and reuse needs.

## Decision drivers

Reusable capability APIs, independent authorization, private browser sessions, and separable deployment/debugging.

## Considered options

Analytical alternatives are a monolith, direct browser-to-domain access, or the observed layered HTTP services. History does not record a formal selection meeting.

## Decision and boundaries

React calls the Experience API/BFF; the BFF invokes the agent or authenticated `/banking` routes; the agent discovers and calls tools through MCP; Cards and FinCrime APIs own mutations. The unauthenticated-style low-level `/cards` adapter is distinct from customer-owned `/banking` operations and must not be treated as the customer boundary.

## Rationale (documented or inferred)

The separation is documented in [the HTTP stack](../http-stack.md); reuse and independent authorization are inferred from the separate apps and contracts.

## Consequences (positive, negative, risks)

Capabilities can be exercised without model routing, but HTTP contracts, service credentials and additional failure modes must be maintained.

## Implementation evidence

- [`create_app` in Experience](../../src/card_chat/experience.py), [`create_app` in the agent](../../src/card_chat/main.py), and [`create_app` in MCP](../../src/card_chat/mcp_server.py).
- [`BankingService` and `/banking` router](../../src/card_servicing/banking.py), [low-level card router](../../src/card_servicing/cards.py), and [FinCrime app](../../src/fincrime_servicing/main.py).
- [Compose service topology](../../compose.yaml).

## Verification

Current run: Not run. Coverage inspected: [`test_authenticated_async_dedup_and_ownership`](../../tests/test_http_services.py) and [`test_azure_compose_service_boundaries_and_private_storage`](../../tests/test_cloud_compose.py).

## Limitations and revisit triggers

Contracts add hops; local insecure mode is not a production trust model. Revisit if boundaries merge, external consumers require versioned APIs, or a distributed deployment is introduced.

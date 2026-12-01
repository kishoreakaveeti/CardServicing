# ADR-0008: Separate OIDC service identity from signed customer delegation

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-002](../asr/002-identity-isolation.md), [ASR-004](../asr/004-least-privilege.md)
- Supersedes / superseded by: None

## Context and problem

Downstream services need both calling-service authorization and bounded customer ownership facts without forwarding a token to the wrong audience.

## Decision drivers

Audience/scoped service credentials, customer isolation, resource ownership and short-lived delegation.

## Considered options

Shared static secrets, forwarding browser tokens, and the observed client-credentials plus signed delegation design were compared retrospectively.

## Decision and boundaries

Each hop obtains an OIDC client-credentials token for the target resource. The Experience service signs an EdDSA assertion containing customer, account/card facts and permissions for `agent`, `mcp`, `cards` and `fincrime`. Middleware verifies issuer, audience, `azp`, scope and delegation; domain code rechecks ownership. `ALLOW_INSECURE_LOCAL=1` is a test/local exception.

## Rationale (documented or inferred)

The no-token-forwarding intent is stated in [`security.py`](../../src/card_chat/security.py); downstream ownership checks make delegation non-authoritative for mutation.

## Consequences (positive, negative, risks)

User and service identity are distinct. Trust depends on key protection, issuer/audience configuration and permission defaults; the assertion can become stale and is revalidated at operation boundaries only where implemented.

## Implementation evidence

- [`Security.verify`, `customer`, `issue_customer`, `protect`](../../src/card_chat/security.py).
- [`Gateway.call`](../../src/card_chat/gateway.py), MCP [`call_tool`](../../src/card_chat/mcp_server.py), and [`BankingService.owns`](../../src/card_servicing/banking.py).
- [Keycloak/identity configuration](../../compose.yaml).

## Verification

Current run: Not run. Coverage inspected: [`test_cards_enforces_customer_account`](../../tests/test_http_services.py), [`test_permissions_reference_ownership_stale_review_and_revocation`](../../tests/test_model_privacy.py), and [`test_remote_fincrime_agent_sends_authorization_headers`](../../tests/test_multi_agent_orchestration.py).

## Limitations and revisit triggers

No mTLS claim is made. Revisit for external identity providers, key rotation, longer workflows, or changed permission defaults.

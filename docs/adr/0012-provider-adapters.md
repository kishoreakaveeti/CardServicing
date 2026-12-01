# ADR-0012: Isolate model and policy infrastructure behind adapters

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-003](../asr/003-model-privacy.md), [ASR-009](../asr/009-modifiability.md), [ASR-013](../asr/013-cost-control.md)
- Supersedes / superseded by: None

## Context and problem

Live model and retrieval infrastructure should be replaceable in tests and have explicit composition points.

## Decision drivers

Offline deterministic testing, dependency injection, provider-specific privacy checks and infrastructure selection.

## Considered options

Provider calls embedded in orchestration, a fully generic abstraction, and the observed narrow ports/adapters were compared retrospectively.

## Decision and boundaries

`Model` exposes provider-neutral turn outcomes; `AnthropicModel` and credential-free `StubModel` implement current behavior. `make_model` supports only Anthropic or stub. Policy document, embedding, vector and evaluator protocols have concrete FastEmbed/Qdrant and deterministic/memory adapters. Optional Anthropic prompt caching is provider-specific.

## Rationale (documented or inferred)

See [infrastructure adapters](../infrastructure-adapters.md). Narrow contracts enable tests without claiming arbitrary provider interchangeability.

## Consequences (positive, negative, risks)

Tests can inject local implementations, but structured-output behavior and cache semantics remain provider-specific.

## Implementation evidence

- [`Model`, `AnthropicModel`, `StubModel`, `make_model`](../../src/card_chat/provider.py).
- [Policy ports](../../src/card_chat/policy/ports.py) and [factory](../../src/card_chat/policy/factory.py).
- [FastEmbed](../../src/card_chat/policy/adapters/embeddings/fastembed_provider.py) and [Qdrant](../../src/card_chat/policy/adapters/vector_stores/qdrant_store.py) adapters.

## Verification

Current run: Not run. Coverage inspected: [`test_actual_anthropic_payload_allowlists_all_sources`](../../tests/test_model_privacy.py), [`test_selected_adapters_only`](../../tests/test_startup_config.py), and [`test_deterministic_local_embedder`](../../tests/test_policy_rag.py).

## Limitations and revisit triggers

Only Anthropic and stub model providers are implemented. Revisit for another provider, changed structured-output contract, or cache portability requirements.

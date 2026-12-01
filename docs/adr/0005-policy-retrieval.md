# ADR-0005: Ground policy assistance in hybrid, versioned retrieval

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown; policy RAG appears in history on 2026-11-18
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-001](../asr/001-policy-safety.md), [ASR-008](../asr/008-policy-integrity.md), [ASR-011](../asr/011-deployability.md)
- Supersedes / superseded by: None

## Context and problem

Semantic retrieval can miss mandatory controls or return stale content; policy-grounded model assistance needs bounded, attributable evidence.

## Decision drivers

Mandatory lookup, semantic relevance, active-version integrity, bounded context and fail-closed restricted actions.

## Considered options

Prompt-only policy, semantic-only search, deterministic-only rules, and the observed hybrid were compared retrospectively.

## Decision and boundaries

FastEmbed and Qdrant are live defaults behind ports. `HybridPolicyRetriever` deterministically adds mandatory documents, then semantic results, and in strict mode verifies policy version, content hash and embedding model. Ingestion is independent of runtime readiness. Evidence informs plans and explanations; it does not authorize writes.

## Rationale (documented or inferred)

Directly documented in [live policy runtime](../live-policy-runtime.md) and implemented in retrieval/ingestion.

## Consequences (positive, negative, risks)

Mandatory controls are not similarity-dependent, but runtime depends on index consistency and live infrastructure. Protective blocking has a narrow local mandatory-policy fallback.

## Implementation evidence

- [`build_runtime_policy_services`](../../src/card_chat/policy/factory.py), [`HybridPolicyRetriever`](../../src/card_chat/policy/adapters/retriever.py), and [`PolicyIngestionPipeline`](../../src/card_chat/policy/pipeline/ingestion.py).
- [`retrieve_for_plan` and `propose_plan`](../../src/card_chat/policy/planning.py) enforce complete mandatory evidence and bounded passages.

## Verification

Current run: Not run. Coverage inspected: [`test_policy_store_indexing_and_mandatory_retrieval`](../../tests/test_policy_rag.py), [`test_policy_reindexing_and_stale_embedding_purge`](../../tests/test_policy_rag.py), and [`test_startup_rejects_missing_or_stale_index`](../../tests/test_live_policy_runtime.py).

## Limitations and revisit triggers

Qdrant/FastEmbed availability and ingestion consistency are operational dependencies. Revisit on embedding/model changes, new mandatory policies, or multi-version activation.

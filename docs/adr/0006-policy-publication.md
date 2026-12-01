# ADR-0006: Separate policy publication from runtime enforcement

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-001](../asr/001-policy-safety.md), [ASR-008](../asr/008-policy-integrity.md)
- Supersedes / superseded by: None

## Context and problem

Live policy changes must keep prose evidence, deterministic rules and active release metadata consistent.

## Decision drivers

Validated publication, version/hash pinning, auditability, reindexing and safe runtime fallback.

## Considered options

Static files only, OPA as the sole PDP, and the observed release store plus Python/OPA adapters were compared retrospectively.

## Decision and boundaries

Publication validates Markdown/rules consistency, indexes the candidate, optionally syncs OPA data, then switches the SQLite active release and records audit data. Runtime `ReleaseRulesSource` feeds Python evaluation. `OPAGeographicEvaluator` can call OPA but explicitly falls back to the local engine; OPA is therefore not proven to be the authoritative runtime PDP.

## Rationale (documented or inferred)

Separation is directly visible in `apply_release`, release-backed sources and the evaluator fallback.

## Consequences (positive, negative, risks)

Policies can change without application code, but Qdrant, release DB and optional OPA can diverge. Indexing and OPA sync occur before the active-release transaction, so publication is not atomic across all stores.

## Implementation evidence

- [`PolicyReleaseStore.apply_release` and `ReleaseRulesSource`](../../src/card_chat/policy/release_store.py).
- [`OPAGeographicEvaluator.evaluate`/`sync_rules`](../../src/card_chat/policy/adapters/opa_evaluator.py), [Rego](../../policies/geographic_replacement.rego), and [rules JSON](../../policies/geographic-replacement-rules.json).
- Publication endpoints in [`create_app`](../../src/card_chat/main.py).

## Verification

Current run: Not run. Coverage inspected: [`test_9_invalid_policy_publication_rejected`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_5_dynamic_policy_apply_removes_kp_exclusion`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), and [`test_versioned_rules_update_reindexes_and_invalidates_old_pins`](../../tests/test_geographic_replacement.py).

## Limitations and revisit triggers

No rollback workflow or cross-store transaction is proven. Revisit when OPA becomes mandatory, publication is distributed, or rollback/approval workflow is added.

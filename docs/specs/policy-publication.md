# As-built journey: Policy publication

- Baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6` (2026-12-01)
- Status: Implemented demonstration behavior; maintainer review pending

## Scope and actors

Draft, validate and apply `POL-006` geographic replacement policy. Actors are FinCrime administrator, agent publication endpoints, release store, embedding/vector store and optional OPA adapter.

## Preconditions

Markdown and rules JSON describe the same policy/version/conditions; configured Qdrant/embedding services are available; caller is authorized by the surrounding service boundary.

## Normal flow

1. Administrator saves or submits a candidate and validates schema, policy ID, version and normalized conditions.
2. Apply chooses/sets the version, parses and chunks Markdown, embeds it and replaces policy vectors.
3. If configured, rules are synced to OPA data.
4. In a SQLite transaction the prior release is deactivated, the new release becomes active and audit data is appended.
5. Runtime document/rules sources read the active release; old workflow pins fail revalidation.

## Alternative and error flows

- Invalid or inconsistent content is rejected before activation.
- Indexing or OPA sync exceptions can abort before SQLite activation. Cross-store compensation/rollback is not implemented; operators must diagnose partial external changes.

## Security and privacy invariants

Only approved/active versions enter strict runtime evidence. Content hash/version/embedding model are checked. Publication is not an authorization to bypass Cards execution controls.

## Contracts and implementation

[`PolicyReleaseStore.validate_candidate`/`apply_release`](../../src/card_chat/policy/release_store.py); [`OPAGeographicEvaluator.sync_rules`](../../src/card_chat/policy/adapters/opa_evaluator.py); publication endpoints in [`main.py`](../../src/card_chat/main.py); [rules](../../policies/geographic-replacement-rules.json) and [Rego](../../policies/geographic_replacement.rego).

## Acceptance tests

[`test_9_invalid_policy_publication_rejected`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_5_dynamic_policy_apply_removes_kp_exclusion`](../../tests/test_fincrime_hitl_and_dynamic_policy.py), [`test_versioned_rules_update_reindexes_and_invalidates_old_pins`](../../tests/test_geographic_replacement.py). Current documentation run: Not run.

## Related architecture

[ASR-008](../asr/008-policy-integrity.md), [ASR-011](../asr/011-deployability.md); [ADR-0005](../adr/0005-policy-retrieval.md), [ADR-0006](../adr/0006-policy-publication.md).

## Proposed future state

Add explicit approval/rollback and a recoverable cross-store publication state machine before production use.

# CardServicing — architecture records bootstrap

## Codex task

You are the principal engineer maintaining this repository. Create documentation-only architecture records for the existing implementation. Treat the checked-out source, configuration, tests and Git history as evidence, not this brief as proof. This is retrospective documentation, not a claim that these records predated implementation. Preserve existing work and respect the code freeze. Do not modify runtime code, tests, dependencies, deployment settings or CI workflows; do not deploy, call live models, or commit/push without explicit permission.

### 1. Inspect before writing

Read repository instructions, git status, current HEAD, README.md, docs/architecture.md, docs/live-policy-runtime.md, docs/model-privacy.md, docs/tool-catalogue.md, docs/langgraph-multi-agent-architecture.md, docs/fincrime-human-approval-live-policy-demo.md, docs/http-stack.md, docs/http-stack-verification.md, docs/health-checks.md, AZURE_DEPLOYMENT.md, compose.yaml, compose.azure.yaml, .github/workflows/ci.yml and relevant source/tests. Search for existing ADRs/ASRs/specs and reuse numbering/conventions if present. Prefer executable paths over stale diagrams; flag contradictions. Do not copy secrets or synthetic customer identifiers into records. Record the actual HEAD SHA and documentation date. Use repository-relative Markdown links, not local filesystem URLs. Distinguish directly verified behavior, documented claims, inferred rationale and proposed future requirements. Do not invent original decision dates, approvals, rejected options, SLOs, TPS or compliance certifications.

### 2. Deliverables

Create docs/adr/README.md (index and lifecycle), docs/adr/0000-template.md, one numbered ADR per verified decision; docs/asr/README.md (index), docs/asr/template.md, one ASR per significant requirement; docs/specs/README.md and concise as-built journey specifications for card replacement, confirmation and replay, FinCrime approval, policy publication and overseas lost-card assistance; docs/architecture-traceability.md; and a brief architecture governance section in existing AGENTS.md or create it if absent. Add links to the existing README without rewriting it. Reuse existing detailed documents rather than duplicating them. If a candidate is unsupported, list it as an open question instead of asserting implementation.

### 3. ADR candidate register

IDs are proposed; renumber only to avoid collisions. Verify every entry against the current branch. Alternatives are retrospective comparisons unless historical evidence exists.

| ID | Candidate decision and rationale | Trade-off / limitation | Starting evidence (inspect content) |
|---|---|---|---|
| ADR-0001 | Separate React channel, Experience API/BFF, agent and Cards/FinCrime capability APIs; keep business operations reusable outside AI | Extra HTTP hops and contracts; distinguish low-level /cards from authenticated /banking routes | src/card_chat/experience.py, src/card_servicing/banking.py, src/card_servicing/cards.py, src/fincrime_servicing/main.py, docs/http-stack.md, tests/test_http_services.py |
| ADR-0002 | LangGraph supervisor and specialist nodes with typed handoffs and bounded orchestration | More orchestration complexity than a single agent; verify actual routing and limits | src/card_chat/orchestration/{graph,supervisor,specialists,contracts,state}.py, tests/test_multi_agent_orchestration.py |
| ADR-0003 | Keep operational authority in deterministic controls; LLM proposes, application validates, domain executes | Rule maintenance; model flexibility constrained; do not imply every check lives in domain API | src/card_chat/policy/evaluator.py, src/card_chat/policy/adapters/evaluator.py, src/card_chat/policy/planning.py, src/card_servicing/banking.py, tests/test_enterprise_policy_scenarios.py |
| ADR-0004 | Catalogue-driven MCP tool discovery, caller eligibility, specialist ownership and model-safe schemas | Catalogue and OpenAPI drift; discovery is not authorization; recheck invocation | src/card_chat/tools.json, catalogue.py, gateway.py, mcp_server.py (all under src/card_chat), docs/cards.openapi.json, tests/test_tool_catalogue.py |
| ADR-0005 | Ground policy recommendations in hybrid retrieval with FastEmbed/Qdrant, mandatory evidence, version/hash checks and bounded context | Index consistency and retrieval failure; semantic similarity alone cannot authorize writes | src/card_chat/policy/factory.py, adapters/retriever.py, pipeline/ingestion.py (under policy), docs/live-policy-runtime.md, tests/test_live_policy_runtime.py, tests/test_policy_rag.py |
| ADR-0006 | Separate policy publication from runtime enforcement; examine exact role of OPA/Rego, active releases, reindexing and Python evaluator | Publication/runtime consistency; do not call OPA the authoritative runtime PDP unless actual execution proves it | policies/geographic_replacement.rego, policies/geographic-replacement-rules.json, src/card_chat/policy/release_store.py, adapters/opa_evaluator.py (under policy), tests/test_fincrime_hitl_and_dynamic_policy.py |
| ADR-0007 | Privacy-safe model boundary using Presidio, scoped private references, trusted structured input and explicit field projection | False positives, in-memory vault lifetime and local data-at-rest risks; not comprehensive DLP | src/card_chat/pii/gateway.py, vault.py, recognizers.py (under pii), src/card_chat/private_inputs.py, model_context.py, docs/model-privacy.md, tests/test_model_privacy.py, tests/test_pii_gateway.py |
| ADR-0008 | OIDC identity, signed delegation and downstream authorization; distinguish user identity and service credentials | Demo permission defaults and trust configuration; verify issuer, audience, scopes and ownership checks | src/card_chat/security.py, gateway.py, mcp_server.py, src/card_servicing/banking.py, docs/model-privacy.md, tests/test_http_services.py |
| ADR-0009 | Customer review before sensitive execution and separate FinCrime human approval for applicable restrictions | Pending state and stale reviews; confirmation is not risk approval | src/card_chat/orchestration/graph.py, src/fincrime_servicing/cases.py, service.py, docs/fincrime-human-approval-live-policy-demo.md, tests/test_fincrime_hitl_and_dynamic_policy.py |
| ADR-0010 | Durable owner-scoped workflow checkpoints in SQLite; separate workflow state from stateless HTTP request processing | Single-host persistence and concurrency limits; no distributed HA claim | src/card_chat/orchestration/persistence.py, src/card_chat/durable.py, tests/test_compound_resumable_workflow.py, tests/test_persistence.py |
| ADR-0011 | Idempotent writes and exact reviewed payload/key replay; ordered compound block-then-replace | Does not guarantee distributed exactly-once; distinguish HTTP and downstream keys; verify uncertain outcome behavior | src/card_servicing/idempotency.py, store.py, src/card_chat/durable.py, tests/test_idempotency.py, docs/live-policy-runtime.md |
| ADR-0012 | Provider and infrastructure adapters: Anthropic and credential-free stub; embedding/vector store ports | Not proof that arbitrary models are interchangeable; verify structured output contracts and optional caching | src/card_chat/provider.py, src/card_chat/policy/ports.py, factory.py, docs/infrastructure-adapters.md, tests/test_model_privacy.py |
| ADR-0013 | Docker Compose on a single Azure VM with Caddy HTTPS and separate services as demo deployment | Single failure domain, no established zero-downtime or multi-replica guarantees | compose.yaml, compose.azure.yaml, infra/, AZURE_DEPLOYMENT.md, tests/test_cloud_compose.py |
| ADR-0014 | Structured observability and health checks, privacy-aware model usage metrics and configured telemetry sinks | Verify actual OpenTelemetry propagation, Azure Blob and any Splunk integration; do not assume complete traces or alerts | src/card_chat/observability.py, src/card_servicing/telemetry.py, docs/health-checks.md, tests/test_service_observability.py, tests/test_blob_telemetry.py |
| ADR-0015 | Explicit concurrency control in the demo agent runtime | Inspect global/process-local lock, worker configuration and throughput constraints; distinguish multi-user correctness from parallel capacity | src/card_chat/main.py, durable.py, turns.py, tests/test_chat.py, tests/test_compound_resumable_workflow.py |

### 4. ASR candidate register

Requirements below are reconstructed candidates for maintainer review, not evidence of original stakeholder approval. Use a quality-attribute scenario: source, stimulus, environment, artifact, response, response measure. Separate normative target from observed evidence. Label verification Not run unless actually run; test existence is not a passing result. A binary acceptance criterion is sufficient when no legitimate numeric target exists.

| ID | Requirement and candidate acceptance criterion | Related ADRs / evidence |
|---|---|---|
| ASR-001 | Policy safety: prohibited replacement denied even if model proposes it; missing mandatory evidence prevents restricted execution | 0003,0005,0006; test_geographic_replacement.py, test_live_policy_runtime.py |
| ASR-002 | Identity isolation: another customer's conversation/account or unauthorized scope cannot permit an operation | 0001,0004,0008,0010; test_model_privacy.py, test_http_services.py |
| ASR-003 | Model privacy: supplied private fields do not appear in serialized model payload; references are scoped and revalidated | 0007,0008,0012; test_pii_gateway.py, test_model_privacy.py |
| ASR-004 | Least privilege: unauthorized tools not exposed and forbidden invocation rejected independently of model output | 0002,0004,0008; test_tool_catalogue.py, test_multi_agent_orchestration.py |
| ASR-005 | Human control: sensitive mutations require appropriate review; eligible overseas replacement remains pending until applicable FinCrime approval; denial prevents replacement | 0003,0009,0010; test_fincrime_hitl_and_dynamic_policy.py |
| ASR-006 | Recovery: persisted pending workflow can resume under its original owner after process restart where supported | 0002,0009,0010; test_compound_resumable_workflow.py, test_persistence.py |
| ASR-007 | Replay safety: repeated same-key/same-payload write must not create a second card; changed payload handled by defined conflict rules | 0010,0011; test_idempotency.py |
| ASR-008 | Policy integrity: approved indexed content matches governing version/hash; invalid evidence or stale pinned plan cannot authorize restricted actions | 0003,0005,0006; test_live_policy_runtime.py |
| ASR-009 | Modifiability: supported operation can be exposed via catalogue/contracts without bespoke UI routing where supported; verify scope of claim | 0001,0002,0004,0012; test_tool_catalogue.py |
| ASR-010 | Operability: service health and telemetry allow diagnosis without leaking private inputs; verify actual cross-service correlation | 0013,0014; test_health.py, test_service_observability.py, test_blob_telemetry.py |
| ASR-011 | Deployability: repeatable documented local/cloud container setup and policy ingestion; no claim of uninterrupted deployments | 0005,0013; test_cloud_compose.py, test_cloud_startup.py |
| ASR-012 | Concurrency and performance: protect overlapping workflow mutations; measure throughput/latency before committing SLOs; quantitative targets TBD | 0010,0011,0015; inspect concurrency tests; no invented load results |
| ASR-013 | Cost control: model calls/token usage observable; verify stub mode, optional caching and cloud budget actions, including whether resource deletion is actually configured | 0012,0013,0014; test_model_privacy.py, test_azure_automation.py |
| ASR-014 | Ordered workflow: in combined block-and-replace, replacement cannot run before successful block and required revalidation | 0002,0003,0009,0011; test_compound_resumable_workflow.py, test_live_policy_runtime.py |

### 5. ADR template (one decision per file)

```markdown
# ADR-NNNN: Decision title

- Status: Implemented — retrospective; pending maintainer review
- Recorded: YYYY-MM-DD (actual documentation date)
- Decision date: Unknown unless supported by history
- Evidence baseline: Git commit SHA
- Related ASRs: links
- Supersedes / superseded by: None or links

## Context and problem
## Decision drivers
## Considered options
## Decision and boundaries
## Rationale (documented or inferred)
## Consequences (positive, negative, risks)
## Implementation evidence (relative file links and symbols)
## Verification (test links, actual results or Not run)
## Limitations and revisit triggers
```

Use Accepted only for actual maintainer acceptance. Proposed, Accepted, Deprecated and Superseded are normal lifecycle states; retrospective implementation status is distinct from approval. Preserve old decisions when superseded.

### 6. ASR template

```markdown
# ASR-NNN: Requirement title

- Status: Reconstructed / proposed / accepted (as evidenced)
- Quality attribute: Security / reliability / modifiability / etc.
- Priority: Proposed priority; maintainer to confirm
- Evidence baseline: Git commit SHA
- Verification status: Not run / passed / failed / partial

## Requirement and rationale
## Quality attribute scenario
- Source:
- Stimulus:
- Environment:
- Artifact:
- Response:
- Response measure:
## Acceptance criteria (Given / When / Then)
## Related ADRs
## Implementation and test evidence
## Gaps, assumptions and open questions
```

### 7. Worked example — use as a seed, not unquestioned fact

ASR-001: A customer requests a replacement while in a prohibited country. Under a valid active demonstration policy, the system must deny the replacement regardless of the LLM recommendation. For a non-prohibited overseas country, the documented journey may instead require FinCrime approval. Verify the actual conditions, examples and transitions against the current rules, not generalized real banking law. The observable measure is no unauthorized replacement mutation; approved cases must still satisfy all other business conditions. Link the exact tests. If current code does not satisfy the requirement, mark partial or gap, not implemented.

ADR-0003: Separate probabilistic intent/planning from deterministic authority. Compare unrestricted model-directed tool execution (unacceptable authorization risk), a purely rule-driven conversational experience (less flexible language interaction), and constrained model proposals with independent controls (observed design). Explain these as analytical alternatives, not a historical selection meeting. Identify exactly which layer validates tool eligibility, evidence, confirmation, geographic restrictions, resource ownership and idempotency. RAG provides policy evidence, grounded explanations and bounded recommendations/plans; deterministic controls retain execution authority. Do not imply retrieval is decorative or that every journey uses RAG. Cite docs/architecture.md and docs/live-policy-runtime.md plus actual code and tests.

### 8. Spec-driven AI development going forward

AGENTS.md should tell coding agents to read linked ASRs, ADRs and journey specs before modifying behavior; treat security and authorization boundaries as constraints; propose an ADR for material architectural changes; update requirement/decision/test links in the same PR; never implement a proposed ADR as though accepted; report conflicts with actual code; add tests when separately authorized to change functionality. Documentation is not runtime enforcement. Existing automated tests and later approved CI guardrails enforce only the invariants they actually check.

Each specification should include scope, actors, preconditions, normal flow, alternative/error flows, security and privacy invariants, contracts, acceptance tests, and links to ASRs/ADRs. Mark simulated assistance checks as simulated. Do not claim Cardless Cash, Kubernetes, Kafka, RabbitMQ, distributed locking, production-grade vault, mTLS, Harness/OPA CI enforcement, multi-region HA, SLO achievement, PCI/APRA compliance or zero downtime unless verified in the checked-out implementation. Put unimplemented items in an explicitly proposed future-state section only when relevant.

### 9. Traceability and completion criteria

Produce a table: ASR ID | requirement | ADR IDs | source paths/symbols | test paths/test names | verification result | gaps. Link both directions in records; include a separate open-risk register. Check every path and anchor, unique IDs, reciprocal references and status consistency. Use git diff --check, git status and inspect the diff to ensure documentation-only changes. Do not run cloud tests, paid model calls or destructive scripts. If safe local tests are run, report exact command/results and environment; otherwise report Not run. Do not claim historical test totals as current results.

Return a concise report listing created/updated files, baseline SHA, validated decisions, discrepancies, unresolved questions and any test/check results. Do not commit or push. Stop after documentation changes.

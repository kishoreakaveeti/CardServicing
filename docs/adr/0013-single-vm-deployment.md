# ADR-0013: Deploy the demo as Docker Compose on one Azure VM

- Status: Implemented — retrospective; pending maintainer review
- Recorded: 2026-12-01
- Decision date: Unknown; Azure implementation history begins by 2026-11-18
- Evidence baseline: `d5555858414a9fdcb3adcf393e31dece3dbb08d6`
- Related ASRs: [ASR-010](../asr/010-operability.md), [ASR-011](../asr/011-deployability.md), [ASR-013](../asr/013-cost-control.md)
- Supersedes / superseded by: None

## Context and problem

The demonstration needs repeatable local and cloud deployment with HTTPS, identity and persistent service data.

## Decision drivers

Operational simplicity, service-boundary fidelity, controlled cost and scripted setup/teardown.

## Considered options

Single process, managed orchestration/Kubernetes, and single-VM Compose were compared retrospectively.

## Decision and boundaries

Local and Azure Compose run separate frontend, Experience, agent, MCP, Cards, FinCrime, identity, Qdrant, OPA and supporting stores. Azure provisions one Ubuntu VM; Caddy terminates HTTPS and containers use named volumes. Keycloak uses MariaDB in Azure. Scripts manage deploy/start/stop/backup/restore/destroy.

## Rationale (documented or inferred)

Directly documented in [Azure operations](../../AZURE_DEPLOYMENT.md) and [Azure Compose](../azure-compose.md).

## Consequences (positive, negative, risks)

The topology is understandable and repeatable, but the VM is a single failure domain. No multi-replica, zero-downtime, multi-region or production-readiness claim is supported.

## Implementation evidence

- [Local Compose](../../compose.yaml), [Azure Compose](../../compose.azure.yaml), [Caddy proxy Compose](../../infra/azure/compose.proxy.yaml), and [`deploy.ps1`](../../infra/azure/deploy.ps1).
- [Azure validation record](../../infra/azure/VALIDATION.md) explicitly marks live Azure gates not tested.

## Verification

Current run: Not run. Coverage inspected: [`test_azure_compose_service_boundaries_and_private_storage`](../../tests/test_cloud_compose.py), [`test_powershell_entrypoints_parse_without_execution`](../../tests/test_azure_automation.py), and [`test_dependency_deadline_is_bounded`](../../tests/test_cloud_startup.py).

## Limitations and revisit triggers

Git history on 2026-11-22 records an unresolved intermittent Azure country-transition issue. Revisit for HA, horizontal scaling, deployment continuity, or after live Azure validation closes documented gates.

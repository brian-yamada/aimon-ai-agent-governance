# AIMON Watchdog: AI Agent Discovery and Governance Monitoring

Making the hidden web of AI agents, connectors, identities and permissions visible to small and midsize businesses.

> **Scope:** Product in active development under TracIT. Cloud infrastructure is deployed and tested; end-to-end customer onboarding and commercial readiness are still being validated. This repository is a public overview. The source code is private.

## The business problem

Businesses are adopting AI agents and automations faster than they can track them. Each agent connects to data, tools and other systems through connectors, API keys and service identities. Large enterprises buy dedicated platforms to see and govern this. Small and midsize businesses usually have no visibility at all: what agents exist, what they can access, and what changed.

## Approach

AIMON is a watchdog, not a control plane. It is **read-only and alert-only**: it discovers and analyzes, then alerts and recommends. It never changes a customer's environment.

| Pillar | What it does |
|---|---|
| **TRACE** | Discovers AI agents, workflows, connectors, identities and their relationships through read-only, API-based access. No network scanning, no customer passwords. |
| **ANALYZE** | Maps relationships and permissions, tracks change, and records unsupported sources as visible gaps rather than ignoring them. |
| **SECURE** | Raises findings and alerts with actionable recommendations. Remediation stays with the customer. |

## Architecture (high level)

```
Customer environment ──read-only API──> Collectors ──signed telemetry──> Ingestion API
                                                                                   │
                                                              Tenant-isolated data store (RLS)
                                                                                   │
                                                              Analysis and detection
                                                                                   │
                                                     Dashboard: inventory, relationship map, alerts, reports
```

- **Cloud:** Azure Container Apps and Jobs, Container Registry, Key Vault, Blob Storage, Log Analytics
- **Identity:** Managed Identity with role-based access; no stored cloud credentials in code
- **Multi-tenancy:** Postgres row-level security for tenant isolation
- **Access:** Cloudflare Zero Trust in front of the portal and APIs
- **First integration:** n8n workflow environments. Discovery identified workflows, assets and relationships in testing.

## Validation

At the December 1, 2026 checkpoint: 739 unit tests and 26 SQL validation checks passing.

## My role

Product design, architecture direction, security requirements, development direction using AI-assisted engineering with evidence-based quality checks, testing and validation, and UI design.

## Not claimed

Commercial customers, production usage at scale, or automated remediation.

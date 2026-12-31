# Architecture decisions and open decisions
All decisions are Proposed pending owner acceptance unless explicitly marked user-confirmed scope. No real-customer or regulatory approval implied.
| ID | Decision | Status | Needed by |
|---|---|---|---|
| [ADR-001](ADR-001-python-backend.md) | Python backend | Proposed | CP-01 |
| [ADR-002](ADR-002-modular-monolith.md) | Modular monolith / workers | Proposed | CP-01 |
| [ADR-003](ADR-003-postgres-system-of-record.md) | Postgres authoritative state | Proposed | CP-01 |
| [ADR-004](ADR-004-api-driven-boundary.md) | API-driven boundary | Proposed | CP-02 |
| [ADR-005](ADR-005-conversation-state.md) | Python conversation engine | Proposed | CP-04 |
| [ADR-006](ADR-006-version-pinning.md) | Immutable configurations | Proposed | CP-03 |
| [ADR-007](ADR-007-provider-adapters.md) | Provider adapters | Proposed | CP-05 |
| [ADR-008](ADR-008-hybrid-surveys.md) | Hybrid structured survey | Proposed | CP-03 |
| [ADR-009](ADR-009-evaluation.md) | Evaluation and human outcomes | Proposed | CP-06 |
| [ADR-010](ADR-010-evidence.md) | Evidence at media boundary | Proposed | CP-05 |
| [ADR-011](ADR-011-background-execution.md) | Durable jobs | Proposed | CP-01 |
| [ADR-012](ADR-012-security.md) | Authentication and authorisation | Proposed | CP-01 |

## Open questions / blocking decisions
| ID | Decision | Owner role | Blocks | Default while unresolved |
|---|---|---|---|---|
| OD-001 | Actual enterprise OIDC identity/claims, API credentials and scopes | Security/platform | Production CP-01; synthetic dev may use strict fake | No production authentication deployment |
| OD-002 | Approved identity checks, AI disclosure, consent/timing and remediation text | Compliance/privacy | Real data/calls CP-05/08 | Synthetic only; no secrets; fail closed |
| OD-003 | AI provider model, approved region, data use and quota | Security/platform | Any actual customer processing | Synthetic approved credentials only |
| OD-004 | PASS sign-off/sampling and suspected vs confirmed rules including threshold | Compliance | CP-06 production | Pilot all human closure; no confirmed finding from model |
| OD-005 | Language coverage and approved translation policy | Compliance | Production surveys | Unsupported language human route |
| OD-006 | Telephony Genesys interface/caller ID/media events/transfer | Telephony/platform | CP-08 | Browser-only |
| OD-007 | Call windows, outreach eligibility, retry caps, timezone, SLA and suppression | Operations/compliance | CP-08 real dial | No real outbound dialing |
| OD-008 | Retention, legal hold, residency and redaction | Privacy/security | Real data | Synthetic evidence only |
| OD-009 | SLO/RPO/RTO, concurrency limits and acceptance thresholds | Platform/product | CP-09 | Initial 10 browser synthetic target, not production guarantee |
| OD-010 | Human role scopes/investigation and external result fields/webhook endpoint | Compliance/integration | CP-02/06/09 | Scoped minimal metadata; webhook off |
| OD-011 | Approved policy for correction/reassignment/resume across attempts | Product/compliance | Cross-call resume/reassignment | Pin assignment, new run each attempt |
| OD-012 | Cloud, network, object storage, managed secrets and backup | Platform | Real data/deployment | Local synthetic stack |

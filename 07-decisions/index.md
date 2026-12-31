# Architecture decisions and open decisions
Revision 0.2.0-proposed. Every decision is **Proposed** pending formal owner acceptance unless it is explicitly marked otherwise. "Owner direction received" means the owner has stated the direction (31 Dec 2026) and the ADR has been aligned to it. Formal acceptance is still recorded at CP-00 sign-off. No real-customer or regulatory approval is implied.

| ID | Decision | Status | Needed by |
|---|---|---|---|
| [ADR-001](ADR-001-python-backend.md) | Python 3.12 backend, Next.js frontend | Proposed — owner direction received | CP-01 |
| [ADR-002](ADR-002-modular-monolith.md) | Modular monolith; workers introduced when required | Proposed — owner direction received | CP-01 |
| [ADR-003](ADR-003-postgres-system-of-record.md) | PostgreSQL authoritative state and outbox | Proposed — owner direction received | CP-01 |
| [ADR-004](ADR-004-api-driven-boundary.md) | API-driven boundary | Proposed | CP-02 |
| [ADR-005](ADR-005-conversation-state.md) | Python conversation engine | Proposed — finalise after SPIKE-01 | CP-04 |
| [ADR-006](ADR-006-version-pinning.md) | Immutable configurations | Proposed | CP-03 |
| [ADR-007](ADR-007-provider-adapters.md) | Provider adapters | Proposed — informed by SPIKE-01 | CP-05 |
| [ADR-008](ADR-008-hybrid-surveys.md) | Hybrid structured survey; assignment selects approved version | Proposed — owner direction received | CP-03 |
| [ADR-009](ADR-009-evaluation.md) | Evaluation authority, status separation, human outcomes | Proposed — owner direction received | CP-06 |
| [ADR-010](ADR-010-evidence.md) | Evidence at media boundary | Proposed | CP-05 |
| [ADR-011](ADR-011-background-execution.md) | PostgreSQL-first durable jobs; TaskIQ/Redis deferred | Proposed — owner direction received | CP-01 |
| [ADR-012](ADR-012-security.md) | BFF + enterprise OIDC; authorisation model | Proposed — owner direction received | CP-01 |
| [ADR-013](ADR-013-organisation-scope.md) | Single enterprise organisation with organisation scope | Proposed — owner direction received | CP-01 |
| [ADR-014](ADR-014-audit-integrity.md) | Append-only hash-chained audit, independent anchoring | Proposed — owner direction received; anchoring OD-013 | CP-01 |

## Open questions / blocking decisions
| ID | Decision | Owner role | Blocks | Default while unresolved |
|---|---|---|---|---|
| OD-001 | Enterprise OIDC IdP, claims, API credentials, scopes, session lifetimes; sign-in audit ownership | Security/platform | Production CP-01; synthetic dev may use synthetic issuer | No production authentication deployment; proposed 30 min idle / 8 h absolute session |
| OD-002 | Approved identity checks, AI disclosure, persona name/voice/brand (CP00-004), consent/recording timing (CP00-047) and remediation text | Compliance/privacy | CP-03 content; real data/calls CP-05/08 | Synthetic only; disclose automated assistant; no human-officer claim; no secrets; fail closed |
| OD-003 | AI provider model, approved region, data use, quota; tester voice processing consent (CP00-045) | Security/platform | SPIKE-01 with real provider; any actual customer processing | Synthetic approved credentials only |
| OD-004 | PASS sign-off/sampling and suspected vs confirmed rules including threshold | Compliance | CP-06 production | Pilot all human closure; no confirmed finding from model |
| OD-005 | Language coverage and approved translation policy (CP00-033) | Compliance | CP-03 | Unsupported language → human route |
| OD-006 | Telephony Genesys interface/caller ID/media events/transfer | Telephony/platform | CP-08 | Browser-only |
| OD-007 | Call windows, outreach eligibility, retry caps, timezone, SLA and suppression | Operations/compliance | CP-08 real dial | No real outbound dialing |
| OD-008 | Retention, legal hold, residency, redaction; audit segment retention | Privacy/security | Real data | Synthetic evidence only |
| OD-009 | SLO/RPO/RTO, concurrency limits and acceptance thresholds | Platform/product | CP-09 | Initial 10 browser synthetic target, not production guarantee |
| OD-010 | Human role scopes/investigation and external result fields/webhook endpoint (incl. exposure of suspected mis-selling, CP00-040) | Compliance/integration | CP-02/06/09 | Scoped minimal metadata; webhook off |
| OD-011 | Correction/reassignment/resume across attempts; snapshot correction (CP00-023) | Product/compliance | CP-02 (correction), CP-03 (reassignment) | Pin assignment, new run each attempt; correction = cancel + resubmit with new reference |
| OD-012 | Cloud, network, object storage, managed secrets and backup | Platform | Real data/deployment | Local synthetic stack |
| OD-013 | Audit anchoring mechanism (KMS key custody, WORM store or RFC 3161 service), checkpoint and verification intervals | Security/compliance | Production (CP-09 gate) | Local unanchored checkpoints; synthetic only |
| OD-014 | Approval of role × permission × scope matrix, SoD rules and group-based SoD residual risk | Security/compliance | CP-01 acceptance | Matrix as proposed in access-control-model.md |
| OD-015 | Outcome rule table and case effective outcome aggregation (CP00-007, CP00-019) | Compliance | CP-06 (rule execution); enum shape frozen for CP-02 | As proposed in compliance-policy-baseline.md and state-machines.md §4–5 |

# CP-00 acceptance checklist — baseline 0.2.0-proposed

**For owner decision.** Tick **Accept**, or note an amendment, for each item. CP-00 is accepted only when the owner signs §8. The implementation agent does not mark any item accepted.

Supporting records: [remediation report](CP-00-remediation.md) · [finding dispositions](CP-00-finding-dispositions.md) · [prototype delta](prototype-delta.md) · [CP-00 gate](../checkpoints/CP-00.md)

## 1. Architecture decisions
| # | ADR | Decision to accept | Accept | Amend |
|---|---|---|---|---|
| 1.1 | [ADR-001](../../07-decisions/ADR-001-python-backend.md) | Python **3.12 pinned**, FastAPI, Pydantic v2, SQLAlchemy 2 + Alembic, uv; Next.js/TypeScript frontend | ☐ | ☐ |
| 1.2 | [ADR-002](../../07-decisions/ADR-002-modular-monolith.md) | Modular monolith; separately deployable API, voice and TaskIQ worker processes, each introduced when its checkpoint requires it | ☐ | ☐ |
| 1.3 | [ADR-003](../../07-decisions/ADR-003-postgres-system-of-record.md) | PostgreSQL authoritative for business state, outbox, scheduling/lease records and BFF sessions; Redis non-authoritative | ☐ | ☐ |
| 1.4 | [ADR-011](../../07-decisions/ADR-011-background-execution.md) | **TaskIQ + Redis is the target execution architecture.** Outbox written transactionally from CP-02. Outbox relay (publication only) + TaskIQ + Redis deployed together at the first checkpoint needing asynchronous tasks (planned CP-06). No custom job framework. | ☐ | ☐ |
| 1.5 | [ADR-012](../../07-decisions/ADR-012-security.md) | Enterprise OIDC through a Next.js BFF; server-side sessions; `__Host-` HttpOnly Secure SameSite=Lax cookie; CSRF protection; machine credentials bound to one source; synthetic auth only in local/test, refused elsewhere at boot | ☐ | ☐ |
| 1.6 | [ADR-013](../../07-decisions/ADR-013-organisation-scope.md) | Single enterprise organisation with an organisation scope dimension; no SaaS multitenancy | ☐ | ☐ |
| 1.7 | [ADR-014](../../07-decisions/ADR-014-audit-integrity.md) | Append-only, hash-chained audit; independent anchoring required before production (mechanism under OD-013) | ☐ | ☐ |
| 1.8 | ADR-008 / ADR-009 / ADR-006 / ADR-005 (direction only) | Assignment selects an approved, immutable survey version; in-call flags are candidates, post-call evaluation is authoritative, human review is separate; backend-controlled conversation state (finalised after SPIKE-01) | ☐ | ☐ |

## 2. CP-01 API contracts ([openapi.yaml](../../04-contracts/openapi.yaml), `x-checkpoint: CP-01`)
| # | Item | Accept | Amend |
|---|---|---|---|
| 2.1 | `GET /health/live`, `GET /health/ready` (unauthenticated; no infrastructure detail) | ☐ | ☐ |
| 2.2 | `GET /api/v1/me` (principal, role assignments, effective permissions) | ☐ | ☐ |
| 2.3 | `GET /api/v1/access/permissions`, `GET /api/v1/access/roles` | ☐ | ☐ |
| 2.4 | `GET/POST /api/v1/access/role-assignments`, `GET …/{id}`, `POST …/{id}/revoke` (reason required; revocation retains the record) | ☐ | ☐ |
| 2.5 | `GET /api/v1/audit-events` (audited before results are returned; fails closed with 503) | ☐ | ☐ |
| 2.6 | `POST /api/v1/audit-integrity/verifications` (bounded range, max 100,000 events) | ☐ | ☐ |
| 2.7 | Cross-cutting: `X-Correlation-ID`, problem-code catalogue, `errors[]` without echoed values, cursor pagination (max 100), `429` + `Retry-After` | ☐ | ☐ |
| 2.8 | Sign-in, callback and sign-out are BFF routes (`/auth/*`), outside the backend contract | ☐ | ☐ |

## 3. Role × permission × scope matrix ([access-control-model.md](../../02-architecture/access-control-model.md))
| # | Item | Accept | Amend |
|---|---|---|---|
| 3.1 | Catalogue of 37 permissions with enforcement checkpoint; machine scopes `callbacks.read/write` kept separate | ☐ | ☐ |
| 3.2 | 7 staff roles; matrix with scope levels O (organisation) / S (assigned scope) / T (assigned task) | ☐ | ☐ |
| 3.3 | Out-of-scope resource → 404; missing permission → 403; every denial audited | ☐ | ☐ |
| 3.4 | **SOD-001** strict: no subject holds SURVEY_MAKER and SURVEY_CHECKER with overlapping scope | ☐ | ☐ |
| 3.5 | **SOD-002** no self-assignment or self-revocation (including through own groups) | ☐ | ☐ |
| 3.6 | **SOD-003** PLATFORM_ADMIN cannot be combined with any evidence, review or `audit.read` role | ☐ | ☐ |
| 3.7 | AUDITOR may read and play back evidence in scope (no download) | ☐ | ☐ |
| 3.8 | Residual risk accepted: SoD for IdP-managed group membership is checked only against sign-in claims | ☐ | ☐ |

## 4. Audit model ([audit-integrity.md](../../02-architecture/audit-integrity.md))
| # | Item | Accept | Amend |
|---|---|---|---|
| 4.1 | No PII, secrets, tokens or content in audit details; opaque actor and entity references | ☐ | ☐ |
| 4.2 | Append-only enforced by DB grants (application role INSERT/SELECT only) plus an immutability trigger | ☐ | ☐ |
| 4.3 | SHA-256 chain over RFC 8785 canonical records; one chain per organisation; sequence serialised by locking the chain head last, in the business transaction | ☐ | ☐ |
| 4.4 | Fail closed: a failed audit write rolls back the change; an audited read returns 503 | ☐ | ☐ |
| 4.5 | Local unanchored checkpoints for CP-01. **Independent anchoring is a production blocker** (OD-013, verified at CP-09). Proposed interval: 1,000 events or 15 minutes. | ☐ | ☐ |

## 5. Prototype delta decisions ([prototype-delta.md](prototype-delta.md))
| # | Item | Accept | Amend |
|---|---|---|---|
| 5.1 | Intentional removals: default-script fallback, browser-upload recording, overwrite-on-correction, invalid-flag coercion, PAS pull (replaced by upstream push) | ☐ | ☐ |
| 5.2 | Behaviour baseline BEH-001..BEH-013 and BEH-020..BEH-026 retained from the prototype. Persona name, voice and brand remain under OD-002; the agent never claims to be human. | ☐ | ☐ |
| 5.3 | Role-play tips go to Test Lab scenario metadata; `focus` becomes survey metadata | ☐ | ☐ |
| 5.4 | Warm line (BEH-026) decided after SPIKE-01 | ☐ | ☐ |
| 5.5 | Root `google-live-requirements.md` and `screenshots/` marked superseded; `99-references/prototype/` preserved verbatim | ☐ | ☐ |

## 6. F001 acceptance criteria ([acceptance-criteria.md](../../05-features/F001-security/acceptance-criteria.md))
| # | Item | Accept | Amend |
|---|---|---|---|
| 6.1 | AC-F001-001..024 (Given/When/Then with measurable pass conditions) and TC-F001-001..024 | ☐ | ☐ |
| 6.2 | NFR coverage at CP-01: NFR-SEC-001/002/003, NFR-AUD-001 (without anchoring), NFR-OBS-001 (correlation only), NFR-ACC-001 (CP-01 screens) | ☐ | ☐ |
| 6.3 | Session lifetimes proposed for CP-01 testing: 30 min idle / 8 h absolute (production values under OD-001) | ☐ | ☐ |

## 7. Confirmations and exception
| # | Item | Confirm |
|---|---|---|
| 7.1 | **CP-01 independence:** no dependency on Gemini or any AI provider, the GoogleLive prototype or its credential, real customer information, or real telephony ([CP-01](../checkpoints/CP-01.md)) | ☐ |
| 7.2 | CP-01 scope is F001 only. All 23 deferred findings stay at their assigned checkpoints ([roadmap](../roadmap.md)). | ☐ |
| 7.3 | SPIKE-01 scope and 5-day timebox approved. Separately issued test credentials and OD-003 approval are required before it starts. It is not a CP-01 prerequisite. | ☐ |
| 7.4 | **CP00-001 remains an unresolved security finding.** Choose one: ☐ remediated (rotated/revoked) **or** ☐ owner gate exception, limited to isolated synthetic development (CP-01/CP-02), with no provider credentials, model access, real data or telephony, not covering SPIKE-01, and stating that retention of the credential file is not permission to access, copy, transmit or use it. | ☐ |

## 8. Owner decision
- ☐ **CP-00 accepted**, with the amendments noted above, if any
- ☐ **Changes requested** (listed below)

Owner: ____________________  Date: ____________  Specs revision (git ref or tag): ____________

Amendments / exception wording:

&nbsp;

On acceptance, the agent records this decision in `08-delivery/acceptance-evidence/` from the owner's explicit statement only. CP-01 implementation starts only after that record exists.

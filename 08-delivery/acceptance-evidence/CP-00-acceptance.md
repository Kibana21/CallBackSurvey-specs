# Checkpoint acceptance record
Checkpoint: **CP-00 — Specification baseline**
Date / approved by: **31 December 2026 / Project owner** (explicit written approval given in the working session. This record transcribes that statement; the agent did not decide acceptance.)
Specs revision and ADRs: see "Revision reviewed" below. ADR-001, 002, 003, 011, 012, 013, 014 (accepted at CP-00); ADR-015 (accepted by owner direction, local-first); directions in ADR-005, 006, 008, 009 (accepted as directions; ADR-005/007 finalised after SPIKE-01)
Backend/frontend revisions: not applicable. `CallBackSurvey-backend` and `CallBackSurvey-frontend` contain only a README; no implementation exists.
Status: **Accepted, with conditions** (below)

## Revision reviewed
| Item | Value |
|---|---|
| Repository | `CallBackSurvey-specs` |
| Base commit | `551646c` (31 Dec 2026 20:08 +08:00, baseline v0.2.0-proposed) |
| Reviewed working-tree changes | Uncommitted final-acceptance clarifications on top of `551646c`: ADR-011 TaskIQ/Redis target, credential exception rule, CP-01 independence, `CP-00-acceptance-checklist.md` (24 modified files, 1 new) |
| **Reviewed content tree** | **`db7d4b68f7bd865bda2c3b4a1473b0db633174bf`** (git tree object of the reviewed working tree, `.DS_Store` excluded; computed with a temporary index and no commit) |
| Post-acceptance edits | (a) Condition 4, credential-access wording: `CP-00-remediation.md`, `CP-00-finding-dispositions.md`, `CP-01.md`. (b) Recording this acceptance: `CP-00.md`, `roadmap.md`, `README.md`, ADR status lines, `07-decisions/index.md`, this record. (c) Owner-directed local-development constraint (second acceptance statement, 31 Dec 2026): new ADR-015; CI wording replaced with local gates in ADR-001, backend-, deployment- and security-architecture, AC-F001-024, TC-F001-009/024 and CP-01.md, with no check weakened. No other requirement, contract or acceptance criterion changed. |
| Verification | After the owner commits, the reviewed tree can be reproduced from the commit preceding the post-acceptance edits. Recommended: commit the reviewed state first, then the post-acceptance edits, and tag `cp-00-accepted`. |

## Acceptance gate evidence
| Gate item (CP-00.md) | Evidence | Actual result | Evidence path | Pass/Fail/Not run |
|---|---|---|---|---|
| Owner reviews baseline, source/target differences, unresolved decisions | Owner statement 31 Dec 2026 | Reviewed checklist, remediation report and disposition register | `08-delivery/reviews/` | Pass (owner) |
| Contract/schema examples and traceability validated | Scratchpad validator `validate.py` (jsonschema, pyyaml, openapi-spec-validator) | 61/61 checks passed on the reviewed tree | `CP-00-remediation.md` §9 | Pass |
| CP-01 feature spec and measurable ACs present | F001 AC/TC 001–024 | Present; accepted by owner (condition 7) | `05-features/F001-security/` | Pass (owner) |
| Formal acceptance of ADR-001/002/003/011/012/013/014 | Owner statement | Accepted; ADR-011 per condition 1 | `07-decisions/` | Pass (owner) |
| Access-control matrix/SoD and CP-01 contracts | Owner statement (condition 7) | Accepted for CP-01 development; production revisit required | `02-architecture/access-control-model.md`, `04-contracts/openapi.yaml` | Pass (owner) |
| CP00-001 remediation or recorded exception | Owner statement (condition 3) | **Exception granted** (below); finding remains **unresolved** | This record | Exception recorded |
| SPIKE-01 scope approval | Owner statement (condition 6) | **Not approved for execution.** It needs separate approval and its credential prerequisites. | `08-delivery/checkpoints/SPIKE-01.md` | Not approved |
| Owner records approval or requested changes | Owner statement | Approved with conditions | This record | Pass (owner) |

## Owner conditions (as stated)
1. TaskIQ and Redis are retained as the target background execution architecture, with deployment deferred until required (ADR-011).
2. The GoogleLive prototype and Gemini credential file stay at their current locations without modification.
3. **CP00-001 remains an unresolved security finding.** A limited gate exception is authorised for isolated synthetic development during CP-01 and CP-02 only. It does not authorise access to, copying, transmission or use of the existing credential file.
4. Credential-access wording in the reports is reconciled with the historical access disclosure (remediation report §10). Done after review, see "Post-acceptance edits".
5. No real customer data, AI provider access or telephony integration is authorised during CP-01 or under this exception.
6. SPIKE-01 execution requires separate approval and satisfaction of its credential prerequisites.
7. The proposed security, role-permission-scope, audit and session-management designs are accepted for **CP-01 development**. Production security decisions and residual risks must be revisited before production deployment (OD-001, OD-013, OD-014 residual risk; CP-09 gate).
8. All deferred findings remain assigned to their respective checkpoints.

## Gate exception — CP00-001
| Field | Value |
|---|---|
| Finding | CP00-001 (Critical): prototype GCP service-account credential stored in `GoogleLive/`, outside the CallBackSurvey repositories |
| Status | **Open / unresolved.** Not remediated. |
| Exception scope | Isolated synthetic development during **CP-01 and CP-02 only** |
| Not covered | SPIKE-01, CP-03 onward, any AI provider access, real customer data, telephony |
| Explicit limitation | Retention of the file is **not** permission to access, copy, transmit or use it |
| Disclosed historical access | Partial read of the first 120 bytes during the initial CP-00 review, before the no-access instruction (remediation report §10) |
| Expiry | End of CP-02, or earlier if any activity outside the scope is proposed |

## Local-development and infrastructure constraints (owner, 31 Dec 2026)
Recorded as ADR-015 (accepted). In summary:
- Development and testing are **local only**. Local execution results are the checkpoint acceptance evidence.
- Not introduced without a checkpoint requirement and owner approval: CI/CD pipelines, GitHub Actions or other host-specific workflows, automated deployment, Kubernetes, Helm, Terraform, Argo CD, Jenkins, SonarQube, cloud provisioning, external secrets-management infrastructure, and unnecessary monitoring infrastructure.
- No remote repository hosting is assumed. **Agents perform no git commits, pushes or remote operations.**
- Quality controls are not weakened: secret scan, dependency audit, lint, format, strict type check, unit/integration/contract tests, migration checks, Playwright E2E and accessibility checks all remain mandatory as local gates.
- The specifications that previously mandated CI (ADR-001, backend-architecture, deployment-architecture, security-architecture, AC-F001-024, TC-F001-009/024, CP-01) were updated to local gates without weakening any check.
- PostgreSQL is used for all integration tests (no SQLite substitution). Tests never delete, truncate or otherwise modify development data.
- TaskIQ and Redis are not deployed in CP-01. The transactional outbox is introduced when CP-02 requires it. TaskIQ, Redis and the outbox relay are introduced together at the first checkpoint that requires asynchronous execution. No competing job framework.
- Scope boundary reaffirmed: no PAS or CRM integration, no policy administration, no customer master, and no upstream enterprise dependency during CP-01.
- Enterprise OIDC activation and validation are a separate prerequisite (OD-001). CP-01 completes with synthetic authentication only, which is restricted to local and test environments.
- The credential rule is restated: the agent must not open, read, print, copy, move, modify, delete, transmit or use the prototype credential file, and must not modify the GoogleLive prototype.

## Post-acceptance owner-directed amendment — local database simplification (31 Dec 2026)
Recorded as **ADR-016** (accepted; amended the same day when the owner specified database `Call360_db`, application schema `callbacksurvey` and test schema `callbacksurvey_test`, replacing the initial `public` schema and `callbacksurvey_test` database wording). It amends ADR-003 and ADR-014 for local development only:
- A single database connection, `APP_DATABASE_URL` (database `Call360_db`, user `Call360_db_user`), with schema `callbacksurvey` for all tables, used for queries, migrations, audit and BFF sessions.
- A manually provisioned test schema `callbacksurvey_test` in the same database, with the same credential and strict live-connection guards.
- No roles, schemas, databases or provisioning are created by the application.

**Limitation acknowledged:** the shared credential can bypass the audit triggers or alter objects. There is no tamper-proof storage and no database-level privilege isolation in development.

**Production requirements retained:** database least-privilege separation and independent anchoring, added as CP-09 gate items.

Revised criteria: AC-F001-009, AC-F001-010, AC-F001-015, AC-F001-016 and TC-F001-009/010/015/016. FR-SEC-003 and FR-SEC-005 wording was aligned; no other acceptance criterion changed.

## Scope and changes
- **Delivered:** specification baseline 0.2.0-proposed as reviewed, including review, remediation, disposition register and acceptance checklist.
- **Not delivered:** any implementation.
- **Deferred:** 23 findings at their assigned checkpoints. 11 findings partially resolved. 1 finding unresolved (CP00-001).
- No finding is changed to "Resolved" by this acceptance. Approvals that the register listed for CP-00 exit (CP00-002, 003, 005, 012, 013, 016, 020 design, 031, 032, 037, 043, 055) are given by this record. Approvals scheduled for later checkpoints (for example CP00-018, 019, 035, 038) remain due at those checkpoints.

## Risks and known flaws
- CP00-001 unresolved. The GCP project ID appeared in the session transcript.
- Production security decisions are pending: IdP and session lifetimes (OD-001), audit anchoring (OD-013), and the group-SoD residual risk (OD-014).
- Gemini Live feasibility is unproven until SPIKE-01, which is not yet approved.
- The CP-02 pre-start findings must be resolved before CP-02 begins.

## Gate
Owner approval: **CP-00 accepted with conditions 1–8, 31 December 2026.** CP-01 may be **planned**. CP-01 implementation starts only after the owner reviews and approves the CP-01 implementation plan. Never report false pass or invented evidence.

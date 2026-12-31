# CP-01 completion and CP-02 handover (for a fresh Claude Code session)

Date: 31 Dec 2026 · CP-01 **accepted** for local synthetic development only ([record](../acceptance-evidence/CP-01/CP-01-acceptance.md)) · **CP-02 not started.**

## 1. Start here (read in this order)
1. `CallBackSurvey-specs/AGENTS.md` and `CLAUDE.md`. The specs repository is the only source of requirements. `99-references/` is history only.
2. `08-delivery/roadmap.md` (pre-start deadlines), `08-delivery/checkpoints/CP-02.md`.
3. ADRs that bind CP-02: ADR-003, ADR-004 (Proposed), ADR-011, ADR-013, ADR-015, ADR-016 (amended). Also `07-decisions/index.md` (OD-010, OD-011, OD-015).
4. `05-features/F002-callback-intake/`, `05-features/F003-case-management/`; `03-data/state-machines.md` §1 (case table C1–C23); `03-data/logical-data-model.md`; `04-contracts/openapi.yaml` (CP-02 operations) and `04-contracts/README.md` (known contract debt).
5. Implementation rules: `CallBackSurvey-backend/AGENTS.md`, `CallBackSurvey-frontend/AGENTS.md`.

## 2. What CP-01 delivered (accepted)
- **Backend** (`CallBackSurvey-backend`, Python 3.12/uv, FastAPI, SQLAlchemy 2 async + psycopg 3, Alembic):
  - fail-closed config;
  - DB target guards with schema pinning;
  - migrations 0001–0005 (organisations, principals, access catalogue, frozen seed v1, role assignments, audit chain with triggers, `bff_sessions`);
  - OIDC bearer validation;
  - fail-closed credential classification;
  - policy engine (role × permission × scope, SoD-001..003);
  - role-assignment API;
  - append-only hash-chained audit with verification and checkpoints;
  - health, correlation, problem errors (405 = `METHOD_NOT_ALLOWED`), pagination, rate limiting;
  - CLI: `db check`, `org bootstrap`, `seed synthetic`, `access bootstrap-admin`, `audit verify|checkpoint`, `test-db prepare-e2e`;
  - local/test-only synthetic OIDC issuer (`tools/synthetic_issuer`).
- **Frontend** (`CallBackSurvey-frontend`, Next.js 16.5 BFF; Node 26 project-local through pnpm `devEngines`):
  - OIDC code + PKCE, server-side sessions in `bff_sessions`, `__Host-` cookie, CSRF guard;
  - `src/proxy.ts` (CSP nonce and security headers);
  - access-admin, audit and verify screens.
- **Tests:** backend 195, frontend 45, Playwright 15. Leak scans on both sides; axe and keyboard/visible-focus checks.

## 3. Environment (no secrets here)
- PostgreSQL 15.12 on localhost:5432. Database `Call360_db`; schemas `callbacksurvey` (dev) and `callbacksurvey_test` (tests); single user `callbacksurvey_user`. The configuration lives in each repository's gitignored `.env.local` (mode 600). **Never print, copy or regenerate it.**
- The application never creates databases, roles or schemas. Tests and `APP_ENV=test` processes use only `callbacksurvey_test`.
- **Never touch `GoogleLive/` or its credential file** (CP00-001 unresolved; the exception covers CP-01/CP-02 only).
- No git commits, pushes, CI/CD, Docker, Redis/TaskIQ or new infrastructure (ADR-011/015).

## 4. Commands
| Purpose | Backend (`make …`) | Frontend (`pnpm …`) |
|---|---|---|
| Full gate | `check` | `check` |
| Tests | `test` (`.venv/bin/pytest -q` is faster) | `test` |
| E2E | — | `e2e` (starts API, issuer and BFF on the test schema; free ports 3000/8000/8090 first) |
| DB | `db-check`, `migrate`, `migrate-test` | — |
| Run | `issuer`, `run` | `dev` |

## 5. Gotchas learned in CP-01 (avoid re-debugging)
- **SQLAlchemy autobegin:** any `execute` starts a transaction. Run identity checks *inside* the `begin()` block, and commit before handing a connection to Alembic.
- Alembic: do not set `version_table_schema`, because the pinned `search_path` already places `alembic_version`.
- `uv`: an unrelated `VIRTUAL_ENV` is exported in this shell. Use `env -u VIRTUAL_ENV uv …` (the Makefile already does).
- macOS has no `timeout`. Wrap long test runs in Python `subprocess` with `start_new_session=True` and kill the process group, otherwise orphaned pytest processes hold the test advisory lock.
- After E2E, kill listeners on ports 3000/8000/8090 (`lsof -ti tcp:PORT | xargs kill`). `pkill` misses `next-server`.
- Next.js 16: use `proxy.ts` (not middleware). Clear `__Host-` cookies with `cookies.set(name, "", cookieOptions(0))`; `cookies.delete` omits `Secure` and is ignored by browsers. Server components must not import constants from `"use client"` modules.
- openid-client sends RFC 6749 form-urlencoded Basic credentials (the issuer decodes them). Logout must not put `id_token_hint` in the browser URL.
- Tests that need real concurrency must use the engine (separate connections) plus `committed_cleanup`, not the shared savepoint connection.
- The leak scan fails the whole run (backend `pytest_sessionfinish`, Playwright global teardown). Keep the sentinel out of legitimately echoed fields.

## 6. Must be addressed before CP-02 implementation starts
### 6.1 Owner decisions or approvals
| Item | Decision needed | Reference |
|---|---|---|
| ADR-004 (API-driven boundary) | Formal acceptance (still Proposed, needed by CP-02) | `07-decisions/ADR-004-api-driven-boundary.md` |
| CP00-006 | Minimum seeded program input fields and classification (DOB, policy/application no., agent ref, purchase date, term, `is_replacement`; whether agent attribution is in scope) | `04-contracts/survey-schemas/program-input.schema.json` |
| CP00-007 / OD-015 | Confirm the outcome enum shape (INCOMPLETE is a run status only; outcome nullable). The rule table itself is due at CP-06. | `03-data/state-machines.md` §3–5 |
| CP00-018, CP00-019 | Approve the case transition table C1–C23 and the effective-outcome projection (shape) | `03-data/state-machines.md` §1, §5 |
| CP00-023 / OD-011 | Snapshot correction policy (interim: cancel + resubmit with a new reference) | decision register |
| CP00-027 | Context-snapshot encryption approach and key hierarchy (recommended: per-case data key for crypto-shredding); local key handling under ADR-015 | security-architecture |
| CP00-038 | Approve 202 + `cancel_requested_at` for cancellation during a live attempt | `04-contracts/README.md` |
| CP00-039 | How test/synthetic traffic is identified (recommended: dedicated synthetic source/program) | — |
| CP00-044 | Data-classification register (PII/sensitive fields, masking by role) | to create in `03-data/` |
| OD-010 | Source-visible case fields and minimal result exposure for CP-02 reads | decision register |
| CP00-001 | Exception expires at the end of CP-02; remediation required before SPIKE-01 or CP-03 | CP-00 acceptance |

### 6.2 Specification work to complete and approve (agent can draft)
| Item | Work | Reference |
|---|---|---|
| CP00-036 | Add CP-02 contracts: staff manual synthetic intake, source-registry admin, case timeline, authorised context view; add SLA/due, cancellation and timeline fields to `CaseDetail` | `04-contracts/openapi.yaml` |
| CP00-041 / CP00-042 | Tailored error responses for `/callback-*` operations; separate source vs staff case projections | openapi |
| CP00-024 | Dedupe hash definition: HMAC-SHA-256 over RFC 8785 canonical payload; included fields | F002 |
| CP00-048 | Minimal configuration model (program_version, survey_version, assignment pin/hash) that CP-03 can extend compatibly | `03-data/logical-data-model.md` |
| CP00-052 / CP00-053 | Rewrite F002/F003 acceptance criteria and test scenarios as measurable Given/When/Then; atomic FR coverage; NFR-REL-001 (outbox atomicity) and NFR-PERF-003 mapping | `05-features/F002…`, `F003…`, traceability matrix |
| P-05 replacement | Replace the CP-01 `AUTH_MACHINE_CLIENTS` placeholder with `source_systems` identity binding (machine tokens with `callbacks.*` scopes) without weakening fail-closed classification | access-control-model, ADR-012 |
| Outbox (ADR-011) | Outbox table and event payload schemas for CP-02 events (written transactionally; **no relay/TaskIQ/Redis in CP-02**) | event-catalogue, domain-event schema |
| CP-02 plan | Prepare a CP-02 implementation plan (batches, AC traceability) for owner approval **before** coding | `08-delivery/plans/` |

### 6.3 Carried constraints (no action, but they must not regress)
- Every CP-01 acceptance criterion and gate stays green. Do not add database roles or credentials. Maintain search-path enforcement and the destructive-operation guards.
- Production blockers stay open: database least privilege, audit anchoring (OD-013), enterprise OIDC (OD-001), CP00-001.

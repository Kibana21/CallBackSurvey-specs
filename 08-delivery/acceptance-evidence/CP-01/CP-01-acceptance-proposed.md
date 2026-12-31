# Checkpoint acceptance record — PROPOSED
Checkpoint: **CP-01 — Platform foundation and security (F001)**
Date / approved by: 31 Dec 2026 / **pending owner decision** (prepared by the implementation agent, who does not accept checkpoints)
Specs revision and ADRs: base `551646c`, tree `db7d4b68…` plus recorded amendments (ADR-015, ADR-016 as amended: database `Call360_db`, schema `callbacksurvey`, test schema `callbacksurvey_test`); ADR-001/002/003/011/012/013/014/015/016
Backend/frontend revisions: uncommitted working trees of `CallBackSurvey-backend` and `CallBackSurvey-frontend` (no git operations performed)
Status: **Accepted by the owner on 31 Dec 2026** (see [CP-01-acceptance.md](CP-01-acceptance.md)). This file is retained unchanged as the acceptance evidence (revision 2).

## 1. Final local gate results (revision 2, 31 Dec 2026, executed on this machine)
| Gate | Command | Result |
|---|---|---|
| Backend full gate | `make check`: ruff check + format, `mypy --strict` (115 files), allowlist, detect-secrets, pip-audit, ruff `S`, pytest including the suite-wide leak scan | **exit 0**: **195 passed**; `LEAK_SCAN ok: log_lines=194 responses=188 audit_rows=1620`; no known vulnerabilities |
| Frontend full gate | `pnpm check`: gen:api, eslint, prettier, `tsc`, vitest, allowlist, `pnpm audit`, secret scan | **exit 0**: **45 passed** (adds the axe tests for the runtime error pages); no known vulnerabilities |
| End-to-end | `pnpm e2e` (Playwright Chromium; API, synthetic issuer and BFF on schema `callbacksurvey_test`; global leak scan) | **exit 0**: **15 passed**; `LEAK_SCAN ok: bff log, api log, 1,060 lines of browser responses; 6 configured secret values checked` |
| Development data untouched | Read-only counts after all runs, as `callbacksurvey_user` on `Call360_db` | `callbacksurvey`: organisations 0, audit_events 0, bff_sessions 0. `callbacksurvey_test`: 1 / 23 / 1. CP-01 tables in `public`: 0 |
| Migrations vs models | `alembic upgrade head` + `alembic check` (dev schema); round-trip in test schema | No drift |

Versions are unchanged from revision 1, plus `axe-core` 4.14.1 (dev only).

## 1a. Final database configuration (owner item 3)
| Item | Value | Enforcement |
|---|---|---|
| Database | `Call360_db` | Taken from `APP_DATABASE_URL`; every live connection verifies `current_database()` |
| Application schema | `callbacksurvey` | Fixed in code (`DEV_SCHEMA`); `search_path` pinned on every connection: backend engine (`core/db.py connect_args`), Alembic (`migrations/env.py`), CLI, BFF `pg` pool (`src/server/session-store.ts`, `options: -c search_path=…`) |
| Test schema | `callbacksurvey_test` | Fixed in code (`TEST_SCHEMA`); selected only when `APP_ENV=test` (pytest harness, `prepare-e2e`, Playwright-launched API and BFF) |
| Credential | Single shared `callbacksurvey_user` in gitignored `.env.local` files (mode 600) | No other roles or credentials; nothing provisioned by the application |
| Schema validation | Live `current_database()` / `current_schema()` / loopback server address (tests); `current_schema()` NULL → refused ("schema … does not exist") | `core/dbtarget.py`, BFF `db-url.ts` (mirror; vitest) |
| Destructive operations cannot target `callbacksurvey` | `tests/integration/db/test_destructive_guards.py`: cleanup refuses a dev target before any statement; refuses a forged target; verifies the **live** schema rather than the declared target (a `pg_catalog` search_path is refused before any DELETE); `alembic downgrade` with the real `.env.local` in local mode is refused before connecting (exit 2, no "Running downgrade") | All passing |
| Documentation | ADR-016 (confirmed amendment), CP-01 plan, both `.env.example`, AGENTS/README | Aligned |

## 2. Acceptance criteria evidence (traceability)
| AC | Tests (actual, passing) | Evidence | Assessment |
|---|---|---|---|
| AC-F001-001 | `tests/integration/api/test_authentication.py::test_invalid_tokens_get_401` (5 variants × 9 StaffOIDC operations); `tests/unit/identity/test_tokens_and_classification.py` | 401 `AUTH_REQUIRED`; body limited to problem fields | **Met** |
| AC-F001-002 | `tests/integration/access/test_access_api.py::test_denials_are_403_and_audited` | 403 `PERMISSION_DENIED`; exactly +1 `access.denied` row per call | **Met** |
| AC-F001-003 | `tests/unit/access/test_policy_scope_sod.py::test_policy_decision_table` (17 cases incl. missing attribute, other organisation); 404 for an unknown assignment | Decision table 100% | **Met.** CP-01 resources are organisation-level; S/T dimension checks are proven at policy level. |
| AC-F001-004 | `test_authentication.py::test_machine_credentials_refused`; classification matrix (fail closed) | Mapped → 403 `CREDENTIAL_TYPE_NOT_PERMITTED`; unmapped or ambiguous → 401 | **Met** |
| AC-F001-005 | `tests/unit/access/test_matrix_conformance.py` (259/259 cells, catalogue, SoD, mutation check); `test_catalogue_db_matches_seed` | specs = seed = DB | **Met** |
| AC-F001-006 | `test_me_for_fixture_principals` (direct role, group-derived role, no roles); contract validation | Schema-valid `Principal`; no email/token fields | **Met** |
| AC-F001-007 | `test_create_assignment_scenarios`; `test_concurrent_maker_and_checker_grants_one_wins` (separate connections); `e2e/access-admin.spec.ts` | 201 + audited; 403 self; 409 SoD ×2 audited; 0 rows on rejection; race → [201, 409] | **Met** |
| AC-F001-008 | `test_revoke_scenarios`; E2E revoke dialog | Permission lost on the next request; 409 VERSION_CONFLICT / ALREADY_REVOKED; row retained | **Met** |
| AC-F001-009 | `tests/integration/db/test_migrations.py` (round-trip + `alembic check` + 11 tables + 2 triggers; downgrade refused for non-test) | Passing; dev-schema `alembic check` clean | **Met** |
| AC-F001-010 | `tests/unit/core/test_dbtarget.py` (forbidden params/env, identity mismatches, static scan); `tests/process/test_unavailable_test_database.py`; `test_isolation.py` | Refusals raise; unavailable DB fails (never skips); dev schema untouched (table above) | **Met** |
| AC-F001-011 | `tests/process/test_boot_refusal.py` (API ×3); `tests/process/preflight.test.ts` (BFF ×3); config unit tests | Exit 78 `CONFIG_INVALID`, port unbound, no secret output | **Met** |
| AC-F001-012 | **Backend suite-wide scan** (`tests/support/leakscan.py` + `tests/conftest.py` `pytest_sessionfinish`): every app log line (structlog + stdlib), every API response (headers + body) and every audit row of the whole run, scanned for the sentinel, JWTs, connection strings, inline `user:pass@host` credentials and bearer values. `tests/integration/api/test_leak_sentinels.py` injects the sentinel via bearer header, malformed token, email/group claims, body, query, cursor, correlation header and an unhandled exception message. **BFF/API/browser scan** (`e2e/leak-scan.teardown.ts`): BFF and API process logs plus every browser-visible response, against the same patterns **and the actual secret values** in both `.env.local` files (never printed). `e2e/leak.spec.ts` runs a sentinel-email principal journey. Config-secret sentinel: `test_boot_refusal.py`, `preflight.test.ts`. | `LEAK_SCAN ok` (backend: 194 log lines, 188 responses, 1,620 audit rows; E2E: 1,060 response lines, 6 secret values) | **Met** |
| AC-F001-013 | `tests/process/test_readiness_outage.py` (TCP proxy cut/restore) | 503 ≤ 2 s; 200 ≤ 10 s; live 200; no host/port/DSN | **Met** |
| AC-F001-014 | `tests/unit/core/test_correlation_and_problems.py`; audit correlation in the sentinel test; `test_search_is_audited_first…` | The same ID appears in header, problem, log and audit row | **Met** |
| AC-F001-015 | `tests/integration/audit/test_audit_db.py::test_ordinary_mutations_rejected_by_triggers` | `AUDIT_IMMUTABLE` ×3; hash unchanged. Limitation: the shared credential can disable triggers (ADR-016). | **Met** (development definition) |
| AC-F001-016 | `test_concurrent_writers_contiguous_and_valid` (50 writers × 20 = 1,000 appends); `test_owner_bypass_tampering_detected` ×3; pure verifier tests; `e2e/audit.spec.ts` | Contiguous 1..1001, VALID, checkpoint at 1000; BROKEN at sequences 5/7/3 with the expected reasons. **Measured append latency: p50 2.6 ms, p95 144.5 ms (n = 1,000).** | **Met** |
| AC-F001-017 | `test_search_is_audited_first_and_admin_denied`; `test_search_fails_closed_when_audit_write_fails` | `audit.queried` committed first; 503 with no results on audit failure; PLATFORM_ADMIN 403 | **Met** |
| AC-F001-018 | `test_error_matrix` (400/415/422 on every CP-01 POST, 404); unit 405 (`METHOD_NOT_ALLOWED` + `Allow`) and 500 cases; contract tests | Problem bodies; no traceback, SQL or paths; pointers without values | **Met** |
| AC-F001-019 | `test_pagination_stable_with_concurrent_inserts` (250 events + 20 concurrent inserts); `test_assignment_pagination_and_limits` | 0 duplicates, 0 omissions; limit 0/101 → 422 | **Met.** Assignment paging is tested without concurrent inserts. |
| AC-F001-020 | `test_rate_limit_429_with_retry_after` (fake clock); limiter unit test | 6th request 429 with `Retry-After` ≥ 1; recovers | **Met** |
| AC-F001-021 | `e2e/auth-session.spec.ts` (deep link + return, forbidden, idle timeout, absolute timeout, sign-out + back) | `__Host-cbs_session` HttpOnly, Secure, SameSite=Lax, Path=/, host-only; no JWT in browser storage or page; `no-store` | **Met** |
| AC-F001-022 | `e2e/csrf.spec.ts`; `tests/unit/server/csrf.test.ts` | Missing token / foreign Origin → 403; no assignment created | **Met** |
| AC-F001-023 | `e2e/accessibility.spec.ts`: axe (wcag2a/aa/21aa) on sign-in, forbidden, signed-out, not-found, assignments list, roles matrix, grant form, revoke dialog, audit search, invalid-filter state and audit verify. **Every** visible focusable element is reached by Tab in DOM order, each with an asserted visible focus indicator (outline or box-shadow); keyboard-only grant; dialog opens with Enter, closes with Escape, and focus returns to the invoking control. Runtime error pages (route error boundary, global error): `tests/component/error-pages.test.tsx` (axe in jsdom; heading, alert, focusable retry; no error details rendered). | Serious/critical = 0; full reachability and visible focus on all pages tested | **Met.** The error pages are verified at component level, because a deterministic server-side runtime error cannot be triggered in E2E without test-only routes. |
| AC-F001-024 | `make check`, `pnpm check`, `pnpm e2e` | All exit 0 (section 1) | **Met** |

CP-01 gate items (CP-01.md):
- NFR mapping: as above.
- Measured audit latency: reported.
- Secret scan: pass.
- Independence: dependency allowlists pass. No AI, telephony, Redis or TaskIQ packages. Synthetic data only. The prototype credential was not accessed.
- Contract conformance: `tests/contract/test_openapi_conformance.py` (route inventory equals contract; responses validate against the specs' schemas).

## 3. Defects found and fixed during verification against the real database
1. Alembic never committed: the identity-check query autobegan a transaction that Alembic treated as external. Fixed (`connection.commit()` before migrating).
2. `alembic check` flagged the version table when `version_table_schema` was set; it was removed, and `search_path` pinning places the table.
3. Guarded cleanup and the tamper test hit SQLAlchemy autobegin conflicts; the identity check now runs inside the same transaction as the deletions.
4. `model_copy(app_env="test")` produced a string, not the enum; the property was made robust.
5. The advisory-lock wait inherited the 2 s `lock_timeout`; it now queues (15 min), as designed.
6. **Synthetic issuer:** env-string parsing for JSON and list settings, and RFC 6749 §2.3.1 form-urldecoding of Basic client credentials. The latter was the cause of the sign-in failure; regression tests were added.
7. **BFF:** a server component imported `ROLES` from a client module; moved to `src/lib/roles.ts`.
8. **BFF: `__Host-` cookies were not cleared on sign-out** (Next's `cookies.delete` omits `Secure`). They are now cleared with full attributes and `Max-Age=0`.
9. **The logout button showed "signed out" even on failure.** It now reports the failure.
10. The test TCP proxy could hang on Python 3.12 `wait_closed`; it is now bounded.
11. Callback failures now log a safe error class and code; in `APP_ENV=test` only, the library's check message is also logged (never tokens or values).

## 3a. Additional defects found by the revision-2 checks (fixed)
12. **Leak scan finding:** sign-out redirected the browser to the issuer with `id_token_hint=<ID token>`, which exposed a token in the browser URL and history (contrary to ADR-012). It now uses `client_id` per OIDC RP-Initiated Logout 1.0.
13. **Accessibility finding:** no visible focus indicator inside `datetime-local` fields (Chromium does not apply `:focus-visible` to the host input). Form fields now show focus on any focus. The top-bar focus colour was also made visible on the dark background.
14. An invalid date in the audit filters threw a runtime error. It is now shown as "The filters are invalid."
15. An older sentinel test put the sentinel in the `name` claim, which `/me` legitimately returns to the same user. It was aligned with AC-F001-012 (sentinel as the email claim).

## 4. Deviations from the approved plan (owner review requested)
- Contract tests are hand-written (schemathesis removed).
- `python-multipart` was added as a dev-only dependency for the synthetic issuer.
- TypeScript 5.9 and ESLint 9 are pinned, as required by the Next.js lint tooling.
- Node 26 LTS is pinned project-locally through pnpm `devEngines`.
- The persona selector is on the issuer page (P-02).
- **Corrected (owner item 4):** 405 now returns standard `405 METHOD_NOT_ALLOWED` with an `Allow` header (RFC 9110). `METHOD_NOT_ALLOWED` was added to the problem-code catalogue in `04-contracts/README.md`. No operation contract required the earlier 404 mapping.
- `axe-core` was added as a dev-only dependency (the engine already used by `@axe-core/playwright`) for component-level accessibility tests.
- Database `Call360_db` with test schema `callbacksurvey_test` (owner direction; ADR-016 amended).
- The DB user is `callbacksurvey_user` (owner-provided; stored only in gitignored `.env.local`, mode 600).
- The secret scan uses inline `pragma: allowlist secret` markers for four test placeholders.

## 5. Known limitations and outstanding production security requirements
- **CP00-001 remains unresolved.** The prototype credential is retained, and the CP-01/CP-02 synthetic-only exception applies.
- **Shared database credential (ADR-016):** no database-level privilege isolation, and the audit triggers can be bypassed by the owner credential. **Least-privilege roles and independent audit anchoring (OD-013) are CP-09 production blockers.**
- Enterprise OIDC is not activated or validated (OD-001); only the synthetic issuer has been exercised. Session lifetimes of 30 min / 8 h are proposed values.
- Group-based SoD is checked only against sign-in claims (accepted residual risk, OD-014).
- The rate limiter is in-process (single instance), and checkpoints are local and unanchored.
- Audit append p95 of 144.5 ms under 50 concurrent writers on a single chain is informational; revisit partitioning (ADR-014) at scale.
- Browser coverage is Chromium only. `openapi-typescript` is in maintenance mode (dev-only generator).
- The BFF process logs little at runtime (8 lines in the E2E run); the leak scan covers them, but their volume is low.
- The runtime error pages are accessibility-tested at component level (see AC-F001-023).

## 6. Local run instructions
1. **Prerequisites:** `uv`, `pnpm`, `make`; PostgreSQL with `Call360_db` and schemas `callbacksurvey` and `callbacksurvey_test` usable by the configured user.
2. **Backend** (`CallBackSurvey-backend`):
   - `make setup`
   - put `APP_DATABASE_URL` and the synthetic-issuer secrets in `.env.local` (see `.env.example`)
   - `make db-check` → `make migrate` → `make seed`
   - `make issuer` (port 8090) and `make run` (port 8000)
3. **Frontend** (`CallBackSurvey-frontend`):
   - `pnpm install`
   - `.env.local` with the same `APP_DATABASE_URL`, `OIDC_CLIENT_SECRET` (equal to the backend issuer secret) and `BFF_SESSION_KEY` (`pnpm gen:key`)
   - `pnpm dev` → http://localhost:3000, then sign in with a synthetic persona
4. **Tests:**
   - backend `make check`
   - frontend `pnpm check`
   - E2E `pnpm e2e` (starts its own servers on the test schema; free ports 3000/8000/8090 first)
5. **Operations:**
   - `uv run callbacksurvey audit verify` / `audit checkpoint`
   - `uv run callbacksurvey access bootstrap-admin --principal-ref … --reason …` (first admin only)

## Gate
Owner approval: **pending**. The agent does not mark CP-01 accepted. Recommended owner decisions:
- all 24 criteria are now assessed as met; confirm the section 4 deviations and section 3/3a fixes;
- commit the working trees if desired.

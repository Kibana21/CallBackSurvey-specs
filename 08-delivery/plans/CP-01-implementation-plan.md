# CP-01 implementation plan — Platform foundation and security (F001)

| Item | Value |
|---|---|
| Status | **Proposed (revision 2) — awaiting owner review.** Revision 2 applies the owner-directed database simplification (ADR-016). No application code may be written until the owner approves this plan. |
| Date | 31 December 2026 |
| Specs basis | CP-00 accepted with conditions ([record](../acceptance-evidence/CP-00-acceptance.md)); reviewed tree `db7d4b68f7bd865bda2c3b4a1473b0db633174bf` on base commit `551646c`, plus the recorded post-acceptance edits |
| Governing documents | F001 [spec](../../05-features/F001-security/spec.md), [acceptance criteria](../../05-features/F001-security/acceptance-criteria.md), [test scenarios](../../05-features/F001-security/test-scenarios.md); [openapi.yaml](../../04-contracts/openapi.yaml) (CP-01 operations); [access-control-model](../../02-architecture/access-control-model.md); [audit-integrity](../../02-architecture/audit-integrity.md); [security-](../../02-architecture/security-architecture.md) and [frontend-architecture](../../02-architecture/frontend-architecture.md); [CP-01 checkpoint](../checkpoints/CP-01.md); ADR-001/002/003/011/012/013/014/015/016 |
| Repositories | `CallBackSurvey-backend`, `CallBackSurvey-frontend` (implementation); `CallBackSurvey-specs` (authority) |

---

## 1. Executive summary
CP-01 builds the secured foundation that every later checkpoint depends on, and nothing more.

**Backend.** A FastAPI backend on Python 3.12 with PostgreSQL. It includes:
- typed fail-closed configuration;
- a single database connection (`APP_DATABASE_URL`) and the `callbacksurvey` schema for all tables (ADR-016);
- a strictly guarded test schema (`callbacksurvey_test`);
- OIDC bearer validation, with a local/test-only synthetic issuer;
- the role × permission × scope policy engine with separation of duties;
- role-assignment administration;
- an append-only, hash-chained audit log with verification;
- health, correlation, problem errors, pagination and rate limiting.

**Frontend.** A Next.js BFF with:
- OIDC Authorization Code + PKCE;
- server-side PostgreSQL sessions, `__Host-` cookies and CSRF protection;
- a protected shell with access-administration, audit and verification screens.

Everything runs and is evidenced **locally** (ADR-015). The only runtime service is the owner's existing PostgreSQL. There is no TaskIQ, Redis, CI/CD, cloud, AI provider or telephony, and no real data. The work is split into seven batches (CP-01A–G), each with measurable exit criteria. All 24 F001 acceptance criteria are traced to batches, components and tests (§14).

**Open decisions.** 14 implementation decisions remain for owner confirmation (§17); P-01 and P-03 are now settled by the owner (ADR-016). Two of them close genuine specification gaps that CP-01 cannot avoid: how the first administrator is bootstrapped, and how machine credentials are recognised before the CP-02 source registry exists. **There are no specification blockers.**

## 2. Current repository assessment
| Repository | State (inspected 31 Dec 2026) | Implication |
|---|---|---|
| CallBackSurvey-backend | Local git repo, one commit; `README.md` only. `AGENTS.md`, `CLAUDE.md` and README now drafted (uncommitted). | Greenfield; no legacy constraints |
| CallBackSurvey-frontend | Local git repo, one commit; `README.md` only. `AGENTS.md`, `CLAUDE.md` and README now drafted (uncommitted). | Greenfield |
| CallBackSurvey-specs | CP-00 accepted. Working tree has uncommitted post-acceptance edits. | The owner should commit before CP-01A so `SPECS_REVISION` can pin a commit (P-13) |
| GoogleLive | Not inspected, not modified, not used (CP00-001) | No dependency |
| Local toolchain | `uv`, `pnpm`, `make`, Docker, `psql` 15 client present. Node 25.x (not LTS). System Python 3.14 (uv installs 3.12). PostgreSQL server version not verified. | Install Node Active LTS. Use the owner's existing PostgreSQL (P-01, settled); confirm its server version at CP-01A. |

## 3. Directory structures

### 3.1 Backend (`CallBackSurvey-backend`)
```text
AGENTS.md  CLAUDE.md  README.md  SPECS_REVISION
pyproject.toml  uv.lock  .python-version (3.12)  Makefile
.env.example  .gitignore  .secrets.baseline (detect-secrets)
alembic.ini
migrations/
  env.py                      # uses APP_DATABASE_URL; downgrade allowed only on the validated test DB
  versions/
    0001_organisations_principals.py      # all tables in schema callbacksurvey (ADR-016)
    0002_access_catalogue.py              # permissions, roles, role_permissions, sod_rules + frozen seed v1
    0003_role_assignments.py
    0004_audit.py                         # audit_events, chain heads, checkpoints, immutability triggers
    0005_bff_sessions.py                  # bff_sessions (schema `callbacksurvey`) used by the frontend BFF
src/callbacksurvey/
  __init__.py
  main.py                     # create_app(): lifespan, middleware, routers, handlers
  core/
    config.py                 # pydantic-settings; APP_ENV; fail-closed validation
    db.py                     # async engine, sessionmaker, UnitOfWork, timeouts
    logging.py                # structlog JSON + redaction processor
    correlation.py            # X-Correlation-ID middleware + contextvar
    errors.py                 # domain exceptions -> Problem (problem codes from specs)
    pagination.py             # opaque cursor encode/decode
    ratelimit.py              # in-process limiter (P-09)
    clock.py  ids.py          # injectable clock / UUID factory
  api/
    deps.py                   # authenticate(), require(permission), get_uow()
    routers/health.py  me.py  access.py  audit.py
  modules/
    identity/  tokens.py (JWT/JWKS validation)  credentials.py (staff vs machine)  principals.py
    access/    catalogue.py  policy.py  scope.py  sod.py  service.py  repository.py  models.py  schemas.py  seed_v1.py
    audit/     canonical.py  writer.py  verifier.py  checkpoints.py  actions.py  service.py  repository.py  models.py  schemas.py
    organisation/  service.py  models.py
  cli/
    __main__.py               # `callbacksurvey …` (typer)
    db.py  seed.py  access.py  audit.py
tools/synthetic_issuer/       # local/test-only OIDC issuer (P-02); not part of the package
  app.py  personas.json  README.md
tests/
  conftest.py                 # test DB guard + advisory lock + cleanup, fake clock, sentinel capture
  unit/        access/ audit/ core/ identity/
  integration/ access/ audit/ api/ db/
  contract/    test_openapi_conformance.py
  process/     test_boot_refusal.py  test_test_db_guard.py  test_readiness_outage.py
  support/     tokens.py (test key minting)  tcp_proxy.py (outage simulation)  specs.py (specs path loader)  testdb.py (URL derivation + guard + cleanup)
```

### 3.2 Frontend (`CallBackSurvey-frontend`)
```text
AGENTS.md  CLAUDE.md  README.md  SPECS_REVISION
package.json  pnpm-lock.yaml  .nvmrc  tsconfig.json  next.config.ts  eslint.config.mjs  .prettierrc
vitest.config.ts  playwright.config.ts  .env.example  .gitignore
scripts/preflight.mjs          # validates env before `next start` / `next dev`; refuses synthetic outside local/test
scripts/gen-api.mjs            # openapi-typescript from $CALLBACKSURVEY_SPECS_PATH
src/
  middleware.ts                # security headers + CSP nonce only (no DB, no auth)
  instrumentation.ts           # runtime config re-validation
  app/
    layout.tsx  globals.css
    (public)/signin/page.tsx  (public)/signed-out/page.tsx
    auth/login/route.ts  auth/callback/route.ts  auth/logout/route.ts
    forbidden/page.tsx  not-found.tsx  error.tsx
    (protected)/layout.tsx     # session gate, nav from /me, env banner, no-store
    (protected)/page.tsx       # home
    (protected)/me/page.tsx
    (protected)/admin/access/roles/page.tsx
    (protected)/admin/access/assignments/page.tsx  new/page.tsx  [id]/page.tsx
    (protected)/admin/audit/page.tsx  verify/page.tsx
    (protected)/**/loading.tsx  error.tsx
    bff/role-assignments/route.ts  bff/role-assignments/[id]/revoke/route.ts  bff/audit-verifications/route.ts
  server/                      # all import 'server-only'
    config.ts  db-url.ts (APP_DATABASE_URL → pg URL)  oidc.ts  session-store.ts  session.ts  crypto.ts  csrf.ts  backend.ts  return-to.ts  problems.ts
  components/                  # AppShell, Nav, DataTable, Pagination, Field, ConfirmDialog, StatusMessage, ProblemAlert, EnvBanner
  lib/api/schema.d.ts          # generated (never hand-edited)
  lib/permissions.ts           # can(perms, code) for rendering only
tests/unit/  tests/component/  tests/process/
e2e/  auth-session.spec.ts  csrf.spec.ts  access-admin.spec.ts  audit.spec.ts  accessibility.spec.ts  fixtures/
```

## 4. Technology and dependency selections
All exact versions are locked in `uv.lock` and `pnpm-lock.yaml` at CP-01A, using the latest stable release of each library. A new dependency needs plan approval.

### 4.1 Backend
| Package | Purpose / rationale |
|---|---|
| fastapi, uvicorn[standard] | API framework and ASGI server (ADR-001) |
| pydantic v2, pydantic-settings | Strict DTOs; typed, fail-closed configuration |
| sqlalchemy[asyncio] 2.x, psycopg[binary] 3.x | Async ORM/Core and PostgreSQL driver. `postgresql+psycopg` matches the owner's `APP_DATABASE_URL` format (ADR-016); SQLAlchemy supports psycopg 3 in both sync (Alembic) and async (API) modes. |
| alembic | Migrations (ADR-001/003) |
| pyjwt[crypto] | JWT validation and JWKS client. RS256/ES256 allowlist. `cryptography` is also used for synthetic issuer keys. |
| httpx | JWKS fetch; ASGI test client |
| structlog | JSON logs with correlation ID and a redaction processor (NFR-SEC-003, NFR-OBS-001) |
| rfc8785 | Canonical JSON for audit hashing (audit-integrity §2) |
| typer | Operator and developer CLI (migrate helpers, seed, bootstrap-admin, audit verify/checkpoint) |
| *dev:* pytest, pytest-asyncio | Test runner |
| *dev:* mypy (strict), ruff (lint + format, incl. `S` security rules) | Static quality |
| *dev:* schemathesis | OpenAPI 3.1 conformance against the specs contract |
| *dev:* pip-audit, detect-secrets | Local dependency audit and secret scan (P-11) |

**Deliberately excluded:**
- TaskIQ and Redis (ADR-011: not in CP-01).
- OpenTelemetry (P-10; correlation through logs is enough for CP-01).
- testcontainers and Docker inside tests.
- SQLite.
- Any AI or telephony SDK.
- Celery.
- Auth libraries that store sessions client-side.

### 4.2 Frontend
| Package | Purpose / rationale |
|---|---|
| next (App Router), react, react-dom, typescript | ADR-001 |
| openid-client | Certified OIDC relying-party library. Code + PKCE, refresh, revocation and end-session, all server-side (ADR-012). Preferred over Auth.js because the specified server-side token store, `__Host-` cookie and header-token CSRF need exact control (P-14). |
| pg | BFF session store in `callbacksurvey.bff_sessions`, connected through `APP_DATABASE_URL` adapted server-side (no Redis) |
| zod | Env/config validation and form validation |
| openapi-typescript, openapi-fetch | Types generated from the specs contract; thin typed client |
| server-only | Prevents server modules leaking into client bundles |
| *dev:* vitest, @testing-library/react, @testing-library/user-event, @testing-library/jest-dom, jsdom | Unit and component tests |
| *dev:* @playwright/test, @axe-core/playwright | E2E and accessibility (AC-F001-021..023) |
| *dev:* eslint, eslint-config-next (includes jsx-a11y), prettier | Lint and format |

**Deliberately excluded:** UI kits, state libraries, data-fetching libraries (server components suffice), analytics, and third-party scripts.

## 5. Local development prerequisites
| Prerequisite | Requirement |
|---|---|
| OS | macOS or Linux |
| uv | Installs Python 3.12 from `.python-version` |
| PostgreSQL | The owner's **existing** local server (`localhost:5432`), with database `Call360_db` (schema `callbacksurvey`) and a manually provisioned `callbacksurvey_test`, and user `callbacksurvey_user` holding development and migration permissions on both. No superuser, Docker or new installation is needed. Requirement: PostgreSQL **14 or later** (needs `gen_random_uuid()`, partial indexes, statement-level `TRUNCATE` triggers and advisory locks, all available since 13). The local `psql` 15 client suggests a compatible installation; the server version is confirmed at CP-01A with `SELECT version()`. |
| Node.js | Active LTS (even-numbered release) pinned in `.nvmrc`, plus `pnpm`. The local 25.x must not be used. |
| make | For backend targets |
| Playwright browsers | `pnpm exec playwright install chromium` |
| Ports | 5432 (PostgreSQL), 8000 (API), 8090 (synthetic issuer), 3000 (BFF). Use `http://localhost`, not `127.0.0.1`, so `__Host-` Secure cookies work in Chromium. |
| Sibling checkouts | `../CallBackSurvey-specs` (required), `../CallBackSurvey-backend` (for frontend E2E) |

## 6. Database and schema design (revised: owner-directed simplification, ADR-016)

### 6.1 Configuration (P-03, settled by owner)
| Item | Value |
|---|---|
| Connection source | `APP_DATABASE_URL`, the **single** source of truth: `postgresql+psycopg://callbacksurvey_user:<password>@localhost:5432/Call360_db`. The password comes only from the owner's local environment. |
| Database | `Call360_db` (taken from `APP_DATABASE_URL`) |
| Development schema | `callbacksurvey` for **all** tables: application, audit, BFF sessions, Alembic version table and every future business domain |
| Test schema | `callbacksurvey_test` in the same database. Manually provisioned by the owner; same user and password. |
| Schema pinning | Every connection sets `search_path` to exactly one schema; nothing is created in `public`. Schema names are fixed in code. |
| Credential use | The same credential serves API queries, Alembic migrations, audit storage and BFF session storage |
| BFF | Reads `APP_DATABASE_URL` server-side only; `db-url.ts` parses it and removes the `+psycopg` driver suffix for Node `pg`. Never exposed to browser code. |
| Not introduced | Separate migration, application or BFF users; owner credentials; group roles; extra schemas; role or database provisioning scripts; superuser dependencies; template or cloned databases; per-test or per-module database creation; grant-management frameworks |
| Credential handling | Never hard-coded, committed, generated or overwritten. `.env.example` contains placeholders only. There is no `make env` that writes credentials. |

### 6.2 CP-01 tables (all in schema `callbacksurvey`; tests: `callbacksurvey_test`)
| Table | Key columns and constraints |
|---|---|
| organisations | id uuid PK, organisation_code text UNIQUE CHECK pattern, name, active, created_at. Exactly one row, created by `seed` or `bootstrap-organisation`; readiness fails if it is missing or differs from `ORGANISATION_CODE`. |
| principals | id uuid PK, organisation_id FK, principal_type CHECK (USER, GROUP), external_ref text, created_at; UNIQUE(organisation_id, principal_type, external_ref). No names or emails stored. |
| permissions | code PK, description, enforced_from_checkpoint |
| roles | code PK, description |
| role_permissions | (role_code, permission_code) PK, scope_level CHECK (O, S, T), staging_only bool |
| sod_rules | id PK (`SOD-00n`), description |
| role_assignments | id uuid PK, organisation_id, principal_id FK, role_code FK, market_codes text[] NULL, program_codes text[] NULL, source_codes text[] NULL, reason text (1..500), granted_by uuid, granted_at, expires_at NULL, revoked_at NULL, revoked_by NULL, revoke_reason NULL, row_version int. CHECK revoked fields all set or all null. Partial UNIQUE index on (principal_id, role_code, scope_digest) WHERE revoked_at IS NULL. Rows are never deleted. |
| audit_events | Exactly per audit-integrity §2; UNIQUE(chain_id, sequence); indexes on (chain_id, sequence DESC), occurred_at, action, (entity_type, entity_ref), actor_ref, correlation_id |
| audit_chain_heads | chain_id PK, organisation_id, last_sequence bigint, last_hash char(64), row_version; genesis row created with the organisation |
| audit_checkpoints | id, chain_id, sequence, hash, created_at, anchor_state (NOT_ANCHORED), anchor_ref NULL; UNIQUE(chain_id, sequence) |
| bff_sessions | id_hash bytea PK (SHA-256 of session id), principal_ref, display_name NULL, token_ciphertext bytea, key_id, csrf_hash bytea, created_at, last_seen_at, idle_expires_at, absolute_expires_at |

**Audit immutability:** a `BEFORE UPDATE OR DELETE` row trigger and a `BEFORE TRUNCATE` statement trigger on `audit_events` raise `AUDIT_IMMUTABLE`.

**Acknowledged limitation (ADR-016):** `callbacksurvey_user` owns these objects. It, or any privileged owner, can disable triggers, alter or drop tables and rewrite rows. Locally, protection against an owner rests only on hash-chain verification; independent anchoring is CP-09. This design does **not** provide tamper-proof storage or database-level privilege isolation. Production least-privilege roles and grants remain required before production (CP-09 gate).

### 6.3 Migrations
- Alembic uses `APP_DATABASE_URL` (synchronous psycopg). `make migrate` targets schema `callbacksurvey`; `make migrate-test` targets schema `callbacksurvey_test`.
- **Downgrades:** `downgrade()` is implemented for every migration. `env.py` permits `downgrade` **only** when the test guard (§6.5) validates the target as `callbacksurvey_test`. Development is forward-only.
- **Access catalogue seed:** `seed_v1.py` holds frozen literal data applied by migration 0002. A catalogue change requires a new migration. AC-F001-005 proves specs table = `seed_v1` = database.
- `alembic check` must report no drift. The application never creates databases, users, roles or schemas; migrations create only tables, indexes, constraints, functions and triggers in the pinned schema.

### 6.4 SQLAlchemy sessions and transaction boundaries
- One async engine per process (`postgresql+psycopg`): `pool_pre_ping`, small pool, `statement_timeout` 5 s and `lock_timeout` 2 s set on connect. Each request gets one `AsyncSession` (`expire_on_commit=False`).
- **Unit of work:** every mutating use case runs in one `async with uow:` transaction containing the domain change, then `audit.writer.append(...)`, which takes the chain-head lock last. Commit, or roll back everything.
- **Audited reads** commit `audit.queried` first, in their own transaction. **Denial and token-rejection audit** uses a separate short transaction.
- Isolation level is READ COMMITTED. Separation-of-duties checks take `pg_advisory_xact_lock(hashtext(principal))`.

### 6.5 Test database strategy and safety guards
**Target.** In `APP_ENV=test` (pytest, Playwright backend, Alembic and BFF), the same `APP_DATABASE_URL` is used unchanged and `search_path` is pinned to `callbacksurvey_test` (ADR-016 amended). There is no second credential. All components use the same resolver (`core/dbtarget.py`; the BFF mirrors it in `db-url.ts`).

**Guards** (all must pass, or the session aborts with a non-zero exit before any non-identity statement):
1. the URL host is `localhost`, `127.0.0.1` or `::1`;
2. no URL parameter can override the destination or schema (`host`, `hostaddr`, `port`, `dbname`, `service`, `servicefile`, `target_session_attrs`, `options`), and none of `PGHOSTADDR`, `PGSERVICE`, `PGSERVICEFILE` is set;
3. after connecting, `current_database()` equals the URL database, `current_schema()` equals `callbacksurvey_test` (it is NULL if the schema has not been provisioned) and the server address is loopback;
4. PostgreSQL is version 14 or later;
5. if the database is unreachable, database tests **fail** with a clear message; they are never skipped.

No test ever runs with `search_path` set to the development schema `callbacksurvey`.

**Serialisation.** The first database fixture acquires a session-level `pg_advisory_lock(<fixed CallBackSurvey test key>)` for the whole run, so concurrent pytest or Playwright runs against `callbacksurvey_test` queue instead of interfering. Integration tests run serially (no parallel workers).

**Setup.** At session start, the harness runs `alembic upgrade head` in schema `callbacksurvey_test`, ensures the frozen catalogue and the synthetic organisation and audit genesis exist, then runs **controlled cleanup** (below).

**Isolation per test:**
- **Default:** each test runs in an outer transaction with SAVEPOINT join mode (`join_transaction_mode="create_savepoint"`), rolled back at teardown. No residue.
- **Committed-data tests** (audit concurrency, tamper, pagination with concurrent inserts, readiness, E2E) use **controlled cleanup** after the test. This is one guarded function, run only after guards 1–4 pass. It deletes rows from CP-01 tables in dependency order, and for audit tables uses `ALTER TABLE … DISABLE TRIGGER USER` → `DELETE` → `ENABLE TRIGGER USER` inside one transaction. It then re-creates the synthetic organisation, the audit genesis and the seed. This is the acknowledged owner capability (ADR-016), confined to the validated test database.
- Never: `CREATE DATABASE`, `DROP DATABASE`, schema creation, or role changes. A static check enforces this (AC-F001-010).

**Determinism.** A fake clock and seeded UUID factory are injected through `core/clock.py` and `core/ids.py`. E2E runs start from controlled cleanup plus the synthetic seed.

### 6.6 Synthetic seed data (`make seed`; refused unless `APP_ENV` is local or test)
- Organisation `SYNTH_ORG` and its audit chain genesis.
- Synthetic principals (`synthetic:<persona>`), with matching personas in the synthetic issuer:

  | Persona | Role and scope |
  |---|---|
  | platform-admin | PLATFORM_ADMIN |
  | auditor | AUDITOR |
  | maker | SURVEY_MAKER, market SG |
  | checker | SURVEY_CHECKER, market SG |
  | reviewer | COMPLIANCE_REVIEWER, market SG |
  | supervisor | SUPERVISOR |
  | ops | OPERATIONS_OFFICER, market SG |
  | no-roles | none |
  | group `synthetic-auditors` | AUDITOR |

- Assignments are granted with actor SYSTEM and audited. The seed is idempotent and loads into schema `callbacksurvey` (dev) or `callbacksurvey_test` (through the test harness).

## 7. Authentication and session design

### 7.1 Backend token validation (`modules/identity`)
- Bearer access token. Algorithm allowlist RS256/ES256. `iss` must equal the configured issuer. `aud` must contain the configured API audience. Checks `exp`/`nbf`/`iat` with 60 s leeway. JWKS is cached by `kid` and refreshed once on an unknown `kid`.
- Claim contract: `sub` (required), `name` (optional display), groups claim (name configurable; default `groups`), `scope`, `client_id`/`azp`.
- **Credential classification (P-05):** a token is a *machine* credential if it carries a `callbacks.*` scope or its `client_id`/`azp` is in `AUTH_MACHINE_CLIENTS`. That setting is a CP-01 configuration placeholder mapping client IDs to synthetic source codes, replaced by `source_systems.identity_binding` in CP-02. On staff routes, a mapped machine credential gets 403 `CREDENTIAL_TYPE_NOT_PERMITTED` and an unmapped one gets 401 `AUTH_REQUIRED`.
- **Principal resolution:** upsert `principals` (USER, `sub`) on first authenticated request. Active role assignments are loaded **per request**, with no cross-request cache, so a revocation takes effect on the next request (AC-F001-008).
- **Token rejection audit:** `auth.token_rejected`, sampled at no more than one event per reason per minute per process (P-07).

### 7.2 Synthetic issuer (local/test only; P-02)
`tools/synthetic_issuer` is a minimal OIDC provider, started with `make issuer` on `127.0.0.1:8090`. It provides:
- discovery, JWKS and `/authorize`, which renders a persona selector (a clarification: the selector sits on the issuer page, so the BFF code path is identical to enterprise OIDC);
- `/token` (authorization_code with **mandatory PKCE S256**, refresh_token, and client_credentials for machine test tokens);
- `/revoke`, `/end_session`.

Keys are generated on first run into `.local/` (gitignored). The issuer refuses to start unless `APP_ENV` is `local` or `test`. It isn't packaged with the API. Both the API and the BFF refuse to trust it in other environments (AC-F001-011).

### 7.3 BFF session (`src/server`)
- **`/auth/login`:** creates `state`, `nonce` and a PKCE verifier, stored in a 5-minute encrypted `__Host-cbs_oidc` cookie. Accepts `returnTo` only as a same-origin relative path (open-redirect guard). Redirects to the issuer.
- **`/auth/callback`:** validates state and nonce, exchanges the code (openid-client), then creates a session:
  - 256-bit random ID; the DB stores SHA-256(ID);
  - tokens encrypted with AES-256-GCM under `BFF_SESSION_KEY` with a `key_id`;
  - CSRF token hash stored with the session in `callbacksurvey.bff_sessions` (same `APP_DATABASE_URL` credential, adapted server-side).

  It sets the `__Host-cbs_session` cookie (HttpOnly, Secure, SameSite=Lax, Path=/, no Domain), rotates the ID at sign-in, and redirects to `returnTo`.
- **Every protected request:** look up the session by hash, enforce idle (30 min) and absolute (8 h) expiry, update `last_seen` at most once a minute, refresh the access token server-side if it expires within 60 s, and destroy the session if refresh fails. Protected responses send `Cache-Control: no-store`.
- **`/auth/logout` (POST + CSRF):** delete the session row, clear the cookie, revoke the refresh token, perform RP-initiated logout where supported, and redirect to `/signed-out`. Expired rows are purged when a sign-in happens (no background job).
- **CSRF:** the per-session token is rendered into a `<meta>` tag by the protected layout. Client mutations send `x-csrf-token`. BFF route handlers require both `Origin == APP_ORIGIN` and a constant-time token match; otherwise they return 403 without calling the backend (AC-F001-022).
- **Headers:** CSP with per-request nonce (middleware), `frame-ancestors 'none'`, `Referrer-Policy: no-referrer`, `X-Content-Type-Options: nosniff`; HSTS outside local (P-15).
- **Fail-closed start:** `scripts/preflight.mjs` runs before `next dev`/`next start` and `instrumentation.ts` re-checks. If `APP_ENV` isn't `local` or `test` and synthetic sign-in is enabled, a synthetic issuer is configured, or a secret is missing, the process exits non-zero before binding a port (AC-F001-011).
- Test environment uses short configured timeouts (e.g. idle 5 s, absolute 20 s) so Playwright can verify expiry without clock manipulation.

## 8. Authorization and scope enforcement design
- **Policy engine** (`modules/access/policy.py`), a pure function:
  - signature: `decide(principal_ctx, permission, resource_scope | None) -> Decision(allowed, scope_level, assignment_id, reason)`;
  - `principal_ctx` = active USER assignments plus GROUP assignments matched by group claims;
  - O-level grant → allow, provided the organisation matches;
  - S-level grant → every dimension must match (a null list matches all), and a resource missing a required attribute → DENY;
  - T-level grant → S plus an object predicate (no T permission is used by a CP-01 endpoint).
- **FastAPI dependency `require(permission, resource=…)`:** returns 403 `PERMISSION_DENIED` when no assignment grants the permission, and 404 `NOT_FOUND` when it is granted but the resource is out of scope. Every denial writes `access.denied` (DENIED), with the permission code but no resource data. If the denial audit itself fails, the request still gets 403 and an error is logged (P-08).
- **Route inventory guard:** a startup assertion and a unit test check that every registered route maps to an OpenAPI operation with `x-permissions` and declares a matching `require(...)`, or is public health.
- **Role assignments:**
  - **Create** (one transaction): `access.admin` → validate the role and scope (organisation code must equal the configured one; code patterns) → SOD-002 self/own-group → 403 → advisory lock on the target → load the target's active assignments → SOD-001 (MAKER and CHECKER with overlapping scope), SOD-003 (PLATFORM_ADMIN with any role granting `evidence.*`, `review.*` or `audit.read`) → 409 `SOD_CONFLICT` → identical active assignment → 409 `DUPLICATE_ASSIGNMENT` → upsert the principal → insert → `access.role_assignment.created` → commit. On a SoD reject, `access.sod_violation_rejected` is committed separately and no row is written.
  - **Revoke:** `access.admin` → `SELECT … FOR UPDATE` → SOD-002 → `expected_row_version` mismatch → 409 `VERSION_CONFLICT` → already revoked → 409 `ALREADY_REVOKED` → set revoke fields and increment `row_version` → audit → commit.
  - Scopes overlap when every dimension intersects, where null means all.
  - Status EXPIRED is derived from `expires_at`.
- **First administrator (P-04, spec gap):** `callbacksurvey access bootstrap-admin --principal-ref <sub> --reason <text>`. It is an operator CLI, allowed only while **no** active PLATFORM_ADMIN exists. The actor is SYSTEM and the action is audited with `details.bootstrap=true`. It has no API surface.

## 9. Audit implementation design
- **Writer** (`audit/writer.py`), called last within the unit of work:
  1. `SELECT … FROM audit_chain_heads WHERE chain_id=:c FOR UPDATE`;
  2. build the record (fields per §2 of audit-integrity; `occurred_at` from the clock; correlation from the contextvar; actor from the request; `details` validated against the per-action schema in `actions.py`);
  3. `hash = sha256(rfc8785(record without hash, recorded_at))`;
  4. INSERT the event and UPDATE the head (sequence, hash, row_version);
  5. if `sequence % CHECKPOINT_EVERY == 0` (default 1,000), INSERT a checkpoint in the same transaction.
- **Action catalogue (CP-01):** `auth.token_rejected`, `access.denied`, `access.role_assignment.created`/`.revoked`, `access.sod_violation_rejected`, `audit.queried`, `audit.verified`. Each has a details schema with **no PII**: IDs, codes, permission and role names, filter field names and values that are codes or timestamps only. `system.config_rejected` is emitted to **stderr only** at boot, because the configuration is not trusted for a database write (P-06; this clarifies audit-integrity §7).
- **Verifier** (`audit/verifier.py`):
  - streams rows by sequence in batches of 1,000 using a server-side cursor;
  - recomputes hashes and checks contiguity, `prev_hash` linkage, checkpoints in range, and the head when the range ends at the tip;
  - returns the first failure with its reason;
  - enforces a range cap of 100,000 (422 above it);
  - is exposed through the API and `callbacksurvey audit verify`;
  - writes `audit.verified` with the result.
- **Time-based checkpoints:** `callbacksurvey audit checkpoint`, run manually or by a local cron if wanted. Scheduled jobs arrive with TaskIQ (ADR-011, planned CP-06). Anchoring is not implemented in CP-01 (OD-013).
- **Search:** filters as specified in the contract; cursor on `(sequence DESC)`; `audit.queried` committed first; returns 503 `DEPENDENCY_UNAVAILABLE` with no results if that write fails.
- **Measurement:** AC-F001-016 runs 50 concurrent writers × 1,000 events in `callbacksurvey_test` (followed by controlled cleanup) and records p50/p95 append latency as measured. No target is invented; the result informs any later ADR-014 partitioning.

## 10. Backend API inventory (from `openapi.yaml`, `x-checkpoint: CP-01`)
| operationId | Method / path | Router → service | Permission | Audit | Problem codes (besides 401/429/500) | ACs |
|---|---|---|---|---|---|---|
| getLiveness | GET /health/live | health | public | — | — | 013 |
| getReadiness | GET /health/ready | health → db probe (1 s timeout) + organisation present | public | — | 503 body = HealthStatus | 013 |
| getCurrentPrincipal | GET /api/v1/me | me → access.service.effective_permissions | authenticated staff | — | 403 CREDENTIAL_TYPE_NOT_PERMITTED | 001, 004, 006, 014 |
| listPermissions | GET /api/v1/access/permissions | access → catalogue | access.read | denial | 403 | 002, 005 |
| listRoles | GET /api/v1/access/roles | access → catalogue | access.read | denial | 403 | 002, 005 |
| listRoleAssignments | GET /api/v1/access/role-assignments | access → service.list | access.read | denial | 403, 422 | 019 |
| createRoleAssignment | POST /api/v1/access/role-assignments | access → service.create | access.admin | created / sod_violation_rejected / denial | 400, 403 (PERMISSION_DENIED, SELF_ASSIGNMENT_FORBIDDEN), 409 (SOD_CONFLICT, DUPLICATE_ASSIGNMENT), 415, 422 | 007, 018 |
| getRoleAssignment | GET /api/v1/access/role-assignments/{id} | access → service.get | access.read | denial | 403, 404 | 003 |
| revokeRoleAssignment | POST …/{id}/revoke | access → service.revoke | access.admin | revoked / denial | 400, 403, 404, 409 (VERSION_CONFLICT, ALREADY_REVOKED), 415, 422 | 008 |
| listAuditEvents | GET /api/v1/audit-events | audit → service.search | audit.read | queried (first) / denial | 403, 422, 503 | 017, 019 |
| verifyAuditIntegrity | POST /api/v1/audit-integrity/verifications | audit → verifier | audit.verify | verified / denial | 400, 403, 415, 422 | 016 |

**Cross-cutting:**
- **Correlation:** `X-Correlation-ID` middleware (AC-014).
- **Errors:** the problem handler maps validation errors to 422 with `errors[].pointer` and no values; malformed JSON → 400; wrong content type → 415; unknown route → 404; unhandled → 500 `INTERNAL_ERROR` (AC-018).
- **Rate limiting:** in-process fixed window per principal (or per client address when anonymous); default 300/min, configurable; `Retry-After` (AC-020).
- OpenAPI docs routes are disabled outside local.

## 11. Frontend screen inventory
| Route | Screen | Data (backend operation) | Shown when | States | ACs |
|---|---|---|---|---|---|
| /signin | Sign-in (environment banner in local/test) | — | unauthenticated | error (sign-in failed), loading | 021, 023 |
| /signed-out | Signed out | — | after logout | — | 021 |
| /forbidden | Access denied | — | 403 from BFF or backend | — | 021, 023 |
| / | Home: delivered areas, own access summary | getCurrentPrincipal | authenticated | loading, error | 021 |
| /me | My access: roles, scopes, effective permissions | getCurrentPrincipal | authenticated | loading, empty (no roles), error | 006 |
| /admin/access/roles | Roles × permissions matrix (read-only), permission catalogue, SoD rules | listRoles, listPermissions | `access.read` | loading, error, forbidden | 005, 023 |
| /admin/access/assignments | Assignments list with filters (principal ref, role, status) and cursor pagination; "Grant role" only with `access.admin` | listRoleAssignments | `access.read` | loading, empty, error, forbidden | 019, 023 |
| /admin/access/assignments/new | Grant form: principal type and ref, role, scope (markets/programs/sources as validated code lists or "all"), reason, optional expiry. Shows problem codes (SOD_CONFLICT, SELF_ASSIGNMENT_FORBIDDEN, DUPLICATE_ASSIGNMENT) inline. | POST via /bff/role-assignments | `access.admin` | validation, submitting, conflict, error | 007, 022 |
| /admin/access/assignments/[id] | Detail; Revoke opens a confirmation dialog with required reason and sends `expected_row_version` | getRoleAssignment; POST via /bff/…/revoke | `access.read`; revoke needs `access.admin` | not found, version conflict, already revoked | 008 |
| /admin/audit | Audit search (filters per contract), results table, pagination; notice that searches are audited | listAuditEvents | `audit.read` | loading, empty, error, 503 unavailable | 017, 019, 023 |
| /admin/audit/verify | Integrity verification form (chain, range) and result (VALID/BROKEN, first broken sequence, reason, checkpoint, anchored = false) | POST via /bff/audit-verifications | `audit.verify` | validation, running, result, error | 016, 023 |

**Navigation:**
- *Administration:* Access (Roles & permissions, Assignments) and Audit (Search, Verify). Each item is rendered only if `/me` grants the permission.
- *User menu:* My access, Sign out.

The environment banner is visible in local and test. Status is never conveyed by colour alone, and there's no CRM or customer navigation (06-ui-ux).

## 12. Implementation batches
The order differs slightly from the suggested A–G: the **audit core moves before authentication and authorisation**, because denial auditing (AC-002) and role-assignment auditing (AC-007) depend on it. Each batch ends with `make check` / `pnpm check` passing and an evidence note in `08-delivery/acceptance-evidence/CP-01/` (created at CP-01A).

### CP-01A — Repository scaffolding and local development foundation
| Aspect | Content |
|---|---|
| Objective | Both repositories build, lint, type-check and run empty test suites locally. The backend app skeleton has config, logging, correlation and error handling. |
| Requirements | FR-SEC-003 (config part), FR-SEC-004 (correlation), FR-SEC-006 (problem errors); NFR-SEC-002/003 (secret scan, redaction); ADR-001/015 |
| Dependencies | Plan approved; P-01, P-11, P-12, P-13 decided |
| Files | Backend: `pyproject.toml`, `uv.lock`, `.python-version`, `Makefile`, `.env.example`, `.gitignore`, `.secrets.baseline`, `SPECS_REVISION`, `src/callbacksurvey/{main.py, core/config.py, core/logging.py, core/correlation.py, core/errors.py, core/clock.py, core/ids.py}`, `tests/unit/core/*`, `tests/process/test_boot_refusal.py` (API part). Frontend: Next.js scaffold, `package.json` scripts, `tsconfig` strict, ESLint/Prettier, Vitest and Playwright configs, `scripts/preflight.mjs`, `scripts/gen-api.mjs`, `src/server/config.ts`, `src/lib/api/schema.d.ts` (generated). |
| Database | None |
| API | None yet (app boots; unknown routes return 404 Problem) |
| Frontend | Bare layout; preflight validation |
| Tests | Config validation (all `APP_ENV` × synthetic/secret combinations); boot refusal exits non-zero, port unbound (API and BFF preflight); correlation ID header and log propagation; problem handler for 400/404/415/422/500 with no stack trace; redaction processor; generated API types compile |
| Exit criteria | `make check` and `pnpm check` exit 0 on a clean checkout. `uv run python --version` reports 3.12.x. detect-secrets finds no new secrets. pip-audit and `pnpm audit --audit-level=high` show no high/critical vulnerabilities (or they are documented with owner-approved exceptions). A dependency allowlist check confirms no AI, telephony, Redis or TaskIQ package. The 6 boot-refusal variants (3 per process) exit non-zero. |
| Evidence | Command transcript, tool versions, exit codes |
| Risks / decisions | Node LTS install; Next.js major chosen at lock time |

### CP-01B — PostgreSQL, SQLAlchemy and Alembic foundation
| Aspect | Content |
|---|---|
| Objective | Single-credential database access (`APP_DATABASE_URL`); migrations 0001–0003; the frozen access catalogue; the guarded `callbacksurvey_test` harness; health/readiness |
| Requirements | FR-SEC-003, FR-SEC-004; ADR-003/013/016; AC-F001-009 (partial; triggers arrive in C), 010, 013; groundwork for 005 |
| Dependencies | CP-01A; the owner's `Call360_db` with schemas `callbacksurvey` and `callbacksurvey_test` available, with `APP_DATABASE_URL` set locally |
| Files | `alembic.ini`, `migrations/env.py`, `versions/0001–0003`, `core/db.py`, `modules/organisation/*`, `modules/access/{models.py, seed_v1.py, catalogue.py}`, `api/routers/health.py`, `cli/{db.py, seed.py}` (organisation part), `tests/conftest.py` (guard, advisory lock, rollback fixtures, controlled cleanup), `tests/support/testdb.py`, `tests/support/tcp_proxy.py`, `tests/integration/db/*`, `tests/process/test_test_db_guard.py`, `tests/process/test_readiness_outage.py` |
| Database | In schema `callbacksurvey` (tests: `callbacksurvey_test`): organisations, principals, permissions, roles, role_permissions, sod_rules, role_assignments. No roles, schemas or databases created. |
| API | GET /health/live, GET /health/ready |
| Frontend | None |
| Tests | Guard (non-local host; each forbidden URL parameter and libpq variable; simulated identity mismatches: dev schema, missing schema, other database, non-local server, PostgreSQL < 14; unavailable database → fail, not skip); static scan for `CREATE`/`DROP DATABASE`; advisory-lock serialisation (a second concurrent run waits); `downgrade base` → `upgrade head` → `alembic check` on `callbacksurvey_test`; downgrade refused for other databases; rollback fixture leaves 0 residue; controlled cleanup restores the seed baseline; readiness 503 ≤ 2 s when the TCP proxy is cut and 200 ≤ 10 s after restore; bodies contain no host/port/DSN; seed catalogue counts (37 permissions, 7 roles, 4 SoD rules) |
| Exit criteria | AC-F001-010 and 013 demonstrated; AC-F001-009 demonstrated for tables (triggers completed in C). Two consecutive full runs give identical results. No test connects to `callbacksurvey`: the guard plus a connection log show only `callbacksurvey_test`. |
| Evidence | Migration round-trip output, catalogue query output, guard test output, connection log, timing measurements |
| Risks / decisions | The owner's server version is confirmed ≥ 14. Schema `callbacksurvey_test` must exist and be empty or contain only CP-01 objects. |

### CP-01C — Audit core and integrity verification (service level)
| Aspect | Content |
|---|---|
| Objective | Append-only, hash-chained audit with writer, verifier, checkpoints and CLI. No HTTP endpoints yet. |
| Requirements | FR-SEC-005; NFR-AUD-001 (excluding anchoring); ADR-014; AC-F001-015, 016 |
| Dependencies | CP-01B |
| Files | `migrations/versions/0004_audit.py`, `modules/audit/{canonical, writer, verifier, checkpoints, actions, repository, models, service}.py`, `cli/audit.py`, `tests/unit/audit/*`, `tests/integration/audit/*` |
| Database | In schema `callbacksurvey` (tests: `callbacksurvey_test`): audit_events, audit_chain_heads, audit_checkpoints, immutability triggers |
| API | None |
| Frontend | None |
| Tests | Canonicalisation vectors (RFC 8785 cases); UPDATE/DELETE/TRUNCATE by the shared credential rejected with `AUDIT_IMMUTABLE`, row unchanged; 50 concurrent writers × 1,000 events give contiguous sequences and VALID; 3 tamper cases (the shared credential disables the triggers inside a transaction in `callbacksurvey_test`, the acknowledged bypass) give BROKEN at the exact sequence with HASH_MISMATCH / SEQUENCE_GAP / PREV_HASH_MISMATCH; a writer failure rolls back the accompanying change; checkpoint inserted at every N; details-schema rejects PII-like fields |
| Exit criteria | AC-F001-015 and 016 demonstrated; AC-F001-009 completed (triggers present and enabled); p50/p95 append latency recorded; the ADR-016 limitation is stated in the evidence |
| Evidence | Test report, measured latency, verifier output |
| Risks / decisions | Chain-head contention (measured, not assumed) |

### CP-01D — Authentication and session management
| Aspect | Content |
|---|---|
| Objective | Backend bearer validation and credential classification; synthetic issuer; BFF sign-in, callback, sign-out, sessions, CSRF, timeouts; minimal protected shell |
| Requirements | FR-SEC-001; NFR-SEC-001; ADR-012; AC-F001-001, 004, 011 (BFF part), 021 (sign-in/timeout/sign-out flows), 022 |
| Dependencies | CP-01C (token-rejection audit); P-02, P-05, P-07, P-14, P-15 decided |
| Files | Backend: `modules/identity/*`, `api/deps.py` (`authenticate`), `tools/synthetic_issuer/*`, `tests/support/tokens.py`, `tests/integration/api/test_authn_rejections.py`, `test_machine_credentials.py`. Frontend: `src/server/{db-url, oidc, session-store, session, crypto, csrf, return-to, backend}.ts`, `src/app/auth/*`, `(schema `callbacksurvey`)/signin`, `signed-out`, `(protected)/layout.tsx` + home, `src/middleware.ts`, `tests/unit/server/*`, `e2e/auth-session.spec.ts`, `e2e/csrf.spec.ts` |
| Database | 0005 `bff_sessions` (schema `callbacksurvey`) |
| API | `authenticate()` applied to all staff routes. The protected test route is the not-yet-authorised `/api/v1/me` stub, which returns the principal only and has no permissions until CP-01E. |
| Frontend | Sign-in, signed-out, protected layout and home |
| Tests | 5 invalid-token variants × all CP-01 staff operations → 401; machine mapped/unmapped → 403/401; PKCE enforced by the issuer; state/nonce mismatch rejected; returnTo open-redirect rejected; session encryption round trip and tamper rejection; idle/absolute expiry; refresh failure destroys the session; logout deletes the row and clears the cookie; cookie attributes and `__Host-` prefix; no token in `document.cookie`, local/session storage or page source; CSRF missing token / foreign Origin → 403 with 0 backend calls |
| Exit criteria | AC-F001-001, 004, 022 demonstrated; the sign-in/expiry/sign-out parts of AC-F001-021 pass in Playwright; the BFF part of AC-F001-011 passes |
| Evidence | pytest and Playwright reports, cookie and header captures |
| Risks / decisions | `__Host-`/Secure cookies on `http://localhost` work in Chromium; Safari behaviour is not part of acceptance |

### CP-01E — Authorization, role assignments, separation of duties and access/audit APIs
| Aspect | Content |
|---|---|
| Objective | Policy engine and scope; `require()`; denial auditing; `/me`; permission and role catalogue endpoints; role-assignment create/get/list/revoke with SoD; audit search and verification endpoints; pagination; rate limiting; bootstrap-admin CLI; synthetic seed |
| Requirements | FR-SEC-001, 002, 005, 006; ADR-012/013; AC-F001-002, 003, 005, 006, 007, 008, 017, 019, 020; API part of 018 |
| Dependencies | CP-01C, CP-01D; P-04, P-08, P-09 decided |
| Files | `modules/access/{policy, scope, sod, service, repository, schemas}.py`, `api/routers/{me, access, audit}.py`, `core/{pagination, ratelimit}.py`, `cli/{access.py, seed.py}`, `tests/unit/access/*` (policy decision table, matrix conformance, SoD, scope overlap), `tests/integration/access/*`, `tests/integration/api/test_audit_api.py`, `test_pagination.py`, `test_rate_limit.py` |
| Database | None new (uses 0004/0005) |
| API | All 11 CP-01 operations complete |
| Frontend | None |
| Tests | Policy table of at least 12 scope cases; 259-cell matrix conformance (specs markdown = `seed_v1` = DB), with a mutation check; 403 + `access.denied` row per operation; 404 out-of-scope lookup; `/me` for 3 fixture principals; SoD scenarios (a)–(d) with row counts; revoke then immediate permission loss; stale/second revoke; concurrent grants of MAKER and CHECKER to one subject leave exactly one success; audit search writes `audit.queried` first, and a forced audit-write failure gives 503 with no results; PLATFORM_ADMIN gets 403 on audit search; 250-event pagination with 20 concurrent inserts gives 0 duplicates and 0 omissions, and limit 0/101 → 422; rate limit 6th request → 429 with Retry-After under a fake clock; bootstrap-admin refused once an admin exists |
| Exit criteria | AC-F001-002, 003, 005, 006, 007, 008, 017, 019, 020 demonstrated |
| Evidence | pytest report, including the generated conformance matrix |
| Risks / decisions | Group-SoD residual risk (accepted at CP-00) |

### CP-01F — Frontend application shell and security administration screens
| Aspect | Content |
|---|---|
| Objective | All §11 screens with permission-based navigation and actions, explicit states and accessibility |
| Requirements | FR-SEC-006 (UI states); NFR-ACC-001; AC-F001-021 (forbidden flow), 023; UI paths of 007, 008, 016, 017 |
| Dependencies | CP-01D, CP-01E |
| Files | `src/app/(protected)/{me, admin/**}`, `src/app/bff/**`, `src/app/forbidden`, `error.tsx`, `not-found.tsx`, `loading.tsx`, `src/components/*`, `src/lib/permissions.ts`, `src/server/problems.ts`, `tests/component/*`, `e2e/{access-admin, audit, accessibility}.spec.ts` |
| Database | None |
| API | Consumes CP-01 operations only, through generated types |
| Frontend | Screens, navigation, grant/revoke/verify flows |
| Tests | Permission-based rendering (nav and action visibility per persona); grant-form validation (required fields, code patterns, reason ≤ 500, expiry in the future); problem-code → message mapping; empty/loading/error/503 states; revoke dialog requires a reason and sends `row_version`; Playwright grant → SoD conflict message → successful grant → revoke; audit search and verify result; forbidden page when `no-roles` opens admin routes, with backend 403; keyboard traversal and axe (serious/critical = 0) on sign-in, forbidden, error, access admin and audit pages |
| Exit criteria | AC-F001-021 (all 4 flows) and 023 demonstrated; UI flows for 007/008/016/017 pass in E2E |
| Evidence | Vitest and Playwright reports, axe results |
| Risks / decisions | CSP nonce compatibility with Next.js dev mode (verify early) |

### CP-01G — Hardening, contract conformance, end-to-end and acceptance evidence
| Aspect | Content |
|---|---|
| Objective | Prove the whole of CP-01 on a clean checkout and produce the acceptance evidence |
| Requirements | AC-F001-012, 018 (full matrix), 024; CP-01 gate items (contract conformance, independence, evidence by local execution) |
| Dependencies | CP-01A–F |
| Files | `tests/contract/test_openapi_conformance.py` (schemathesis: all CP-01 operations, positive and negative, with synthetic auth); `tests/integration/api/test_error_matrix.py`; sentinel capture plugin in `tests/conftest.py` plus Playwright log capture; `08-delivery/acceptance-evidence/CP-01/CP-01-acceptance-proposed.md` |
| Database | None |
| API | Fixes only |
| Frontend | Fixes only |
| Tests | Error matrix (5 cases × applicable operations); sentinel `SENTINEL-7f3c` count = 0 across backend logs, responses, problem bodies, audit details and BFF logs; schemathesis conformance; full `make check`, `pnpm check`, `pnpm e2e`; dependency allowlist re-check (no AI, telephony, Redis or TaskIQ; no outbound calls other than to the local issuer) |
| Exit criteria | All 24 ACs demonstrated, with an evidence row each; all gate commands exit 0 on a clean checkout; proposed acceptance record written. **The owner accepts. Not the agent.** |
| Evidence | Full transcripts, versions, specs revision, synthetic fixture IDs, known limitations |
| Risks / decisions | Schemathesis OpenAPI 3.1 coverage gaps, where hand-written contract tests fill in |

**Batch dependencies:** A → B → C → D → E → F → G. Frontend work in D can proceed in parallel with backend D once the token contract and the issuer exist.

## 13. Local testing strategy
| Layer | Tooling | Database | Scope |
|---|---|---|---|
| Backend unit | pytest | none | policy, scope, SoD, canonicalisation, verifier logic, config, pagination, rate limiter, redaction |
| Backend integration | pytest + httpx ASGI | `callbacksurvey_test` (guarded, serialised, rollback or controlled cleanup) | API behaviour, persisted state, audit rows, grants, concurrency, migrations |
| Backend contract | schemathesis + hand-written cases | `callbacksurvey_test` | Responses conform to the specs `openapi.yaml`; every CP-01 operation exists; no undocumented routes |
| Backend process | pytest + subprocess | none / `callbacksurvey_test` | boot refusal, harness guard, readiness under outage (TCP proxy, the real server is never stopped) |
| Frontend unit/component | Vitest + Testing Library | none | config, CSRF, session crypto, returnTo, permission rendering, forms, problem mapping |
| Frontend process | Vitest + child_process | none | preflight refusal |
| E2E + accessibility | Playwright + axe-core (Chromium) | `callbacksurvey_test`: `make e2e-backend` holds the advisory lock, migrates, runs controlled cleanup and seeds | sign-in/expiry/sign-out, forbidden, CSRF, admin flows, audit flows, keyboard and axe |

**Rules:**
- Every test names its AC/TC.
- Tests assert persisted state and audit rows.
- Negative paths are mandatory.
- Time is controlled with a fake clock (backend) or short configured timeouts (E2E).
- Playwright `webServer` starts the API (`APP_ENV=test`), the synthetic issuer and the BFF, all using the URL derived for `callbacksurvey_test`. Teardown runs controlled cleanup; no database is created or dropped.
- Completeness is judged by AC coverage (§14), not by test counts.

## 14. Requirement-to-implementation traceability (all 24 F001 ACs)
| AC | Requirement(s) | Batch | Implementation components | Tests (planned location) | Evidence |
|---|---|---|---|---|---|
| AC-F001-001 | FR-SEC-001; NFR-SEC-001 | D | `identity/tokens.py`, `api/deps.authenticate` | `tests/integration/api/test_authn_rejections.py` (parametrised over CP-01 StaffOIDC operations from specs) | pytest report |
| AC-F001-002 | FR-SEC-001; NFR-SEC-001 | E | `access/policy.py`, `deps.require`, audit `access.denied` | `tests/integration/access/test_denials.py` | pytest + audit row counts |
| AC-F001-003 | FR-SEC-001; ADR-013 | E | `access/scope.py`, `policy.py` | `tests/unit/access/test_policy_scope.py`; `tests/integration/access/test_out_of_scope_404.py` | decision table output |
| AC-F001-004 | FR-SEC-001; NFR-SEC-001 | D | `identity/credentials.py` | `tests/integration/api/test_machine_credentials.py` | pytest report |
| AC-F001-005 | FR-SEC-002; OD-014 | B + E | `access/seed_v1.py`, migration 0003, `catalogue.py` | `tests/unit/access/test_matrix_conformance.py` (+ mutation check) | 259/259 cell report |
| AC-F001-006 | FR-SEC-002 | E | `routers/me.py`, `access.service.effective_permissions` | `tests/integration/access/test_me.py`; contract tests | pytest report |
| AC-F001-007 | FR-SEC-002; SOD-001..003 | E (+F UI) | `access/service.create`, `sod.py` | `tests/integration/access/test_assignment_create.py`; `e2e/access-admin.spec.ts` | row counts, audit rows |
| AC-F001-008 | FR-SEC-002 | E (+F UI) | `access/service.revoke` | `tests/integration/access/test_assignment_revoke.py`; `e2e/access-admin.spec.ts` | pytest report |
| AC-F001-009 | FR-SEC-003 | B + C | migrations 0001–0005, `migrations/env.py` downgrade guard | `tests/integration/db/test_migrations.py` | round-trip output, catalogue/trigger query |
| AC-F001-010 | FR-SEC-003 | B | `tests/support/testdb.py` guard, `conftest.py` | `tests/process/test_test_db_guard.py`, static scan | 5 refusals, statement log = 0, 0 `CREATE`/`DROP DATABASE` |
| AC-F001-011 | FR-SEC-003; NFR-SEC-002 | A (API), D (BFF) | `core/config.py`, `scripts/preflight.mjs`, `instrumentation.ts` | `tests/process/test_boot_refusal.py`; `tests/process/preflight.test.ts` | exit codes, port check |
| AC-F001-012 | NFR-SEC-003 | G | `core/logging.py` redaction, audit details schemas | sentinel capture plugin (whole suite) + Playwright log scan | sentinel count = 0 |
| AC-F001-013 | FR-SEC-004 | B | `routers/health.py` | `tests/process/test_readiness_outage.py` (TCP proxy) | timings, body scan |
| AC-F001-014 | FR-SEC-004; NFR-OBS-001 | A | `core/correlation.py`, logging, problem handler, audit writer | `tests/integration/api/test_correlation.py` | header/log/audit matches |
| AC-F001-015 | FR-SEC-005; NFR-AUD-001 | C | migration 0004 triggers | `tests/integration/audit/test_append_only.py` | `AUDIT_IMMUTABLE` errors, unchanged hash, limitation note |
| AC-F001-016 | FR-SEC-005; NFR-AUD-001 | C (+F UI) | `audit/writer.py`, `verifier.py` | `tests/integration/audit/test_chain_concurrency.py`, `test_tamper_detection.py`; `e2e/audit.spec.ts` (verify UI) | latency figures, failure sequences |
| AC-F001-017 | FR-SEC-005; NFR-AUD-001 | E (+F UI) | `audit/service.search` | `tests/integration/api/test_audit_api.py`; `e2e/audit.spec.ts` | fault-injection result |
| AC-F001-018 | FR-SEC-006 | A + G | `core/errors.py` | `tests/unit/core/test_problems.py`; `tests/integration/api/test_error_matrix.py` | body scan |
| AC-F001-019 | FR-SEC-006 | E | `core/pagination.py` | `tests/integration/api/test_pagination.py` | duplicates/omissions = 0 |
| AC-F001-020 | FR-SEC-006 | E | `core/ratelimit.py` | `tests/integration/api/test_rate_limit.py` | fake-clock transcript |
| AC-F001-021 | FR-SEC-001/006; NFR-SEC-001 | D + F | BFF auth routes, session, protected layout, forbidden page | `e2e/auth-session.spec.ts` (4 flows) | Playwright report, cookie/header capture |
| AC-F001-022 | FR-SEC-001; NFR-SEC-001 | D | `server/csrf.ts`, `/bff/*` handlers | `tests/unit/server/csrf.test.ts`; `e2e/csrf.spec.ts` | backend call count = 0 |
| AC-F001-023 | NFR-ACC-001 | F | components, pages | `e2e/accessibility.spec.ts` | axe serious/critical = 0 |
| AC-F001-024 | NFR-SEC-002/003 | A + G | Makefile `check`, package.json `check`/`e2e` | full local gate on a clean checkout | transcripts, versions, exit codes |

**NFR coverage at CP-01:**
- NFR-SEC-001 → 001, 002, 004, 021, 022
- NFR-SEC-002 → 011, 024
- NFR-SEC-003 → 012, 024
- NFR-AUD-001 → 015, 016, 017 (anchoring and role-based DB denial excluded; CP-09)
- NFR-OBS-001 → 014 (correlation only)
- NFR-ACC-001 → 023

## 15. Acceptance criteria and corresponding tests
Every AC-F001-nnn is verified by TC-F001-nnn as specified in [test-scenarios.md](../../05-features/F001-security/test-scenarios.md). §14 gives the concrete test locations. The plan does not change any AC or TC. Clarifications from the decisions in §17 (for example, the TCP-proxy outage technique for TC-F001-013 and the issuer-hosted persona selector) are recorded in the CP-01 evidence as implementation details, not as changes to the criteria. If an AC is found not to be testable as written, implementation stops and the owner is asked.

## 16. Local operational commands
| Activity | Backend (`CallBackSurvey-backend`) | Frontend (`CallBackSurvey-frontend`) |
|---|---|---|
| Install dependencies | `make setup` (`uv sync --frozen`) | `pnpm install --frozen-lockfile` |
| Configure local env | Copy `.env.example` to `.env.local` **manually** and set `APP_DATABASE_URL` yourself (never generated or overwritten by tooling) | Copy `.env.example` to `.env.local` and set the same `APP_DATABASE_URL`, `BFF_SESSION_KEY` (`pnpm gen:key` prints a value; it doesn't write files), and the synthetic issuer client ID/secret |
| Check database connectivity | `make db-check` (prints database, effective schema and server version for dev and test; read-only) | — |
| Apply migrations | `make migrate` (schema `callbacksurvey`), `make migrate-test` (schema `callbacksurvey_test`, guarded) | — (owned by backend) |
| Load synthetic seed | `make seed` (local/test only) | — |
| Start synthetic issuer | `make issuer` (127.0.0.1:8090) | — |
| Start backend | `make run` (127.0.0.1:8000, `APP_ENV=local`) | — |
| Start frontend | — | `pnpm dev` (http://localhost:3000) |
| Backend tests | `make test` / `make test-unit` / `make test-integration` / `make test-contract` | — |
| Frontend tests | — | `pnpm test` |
| Playwright | — (provides `make e2e-backend`) | `pnpm e2e` (starts API, issuer and BFF against `callbacksurvey_test`) |
| Lint / format | `make lint` / `make format` | `pnpm lint` / `pnpm format` |
| Type check | `make typecheck` (`mypy --strict`) | `pnpm typecheck` (`tsc --noEmit`) |
| Security checks | `make security` (detect-secrets, pip-audit, ruff `S` rules) | `pnpm security` (`pnpm audit --audit-level=high`, detect-secrets via `uvx`) |
| Full local gate | `make check` | `pnpm check`, then `pnpm e2e` |
| Audit operations | `uv run callbacksurvey audit verify`, `… audit checkpoint` | — |
| Bootstrap first admin (non-synthetic) | `uv run callbacksurvey access bootstrap-admin --principal-ref <sub> --reason "<text>"` | — |

## 17. Outstanding decisions and risks

### 17.1 Decisions for owner approval
| ID | Decision | Recommendation | Why it is needed |
|---|---|---|---|
| P-01 | Local PostgreSQL provisioning | **Settled by owner:** existing local PostgreSQL (≥ 14 required; version confirmed at CP-01A). No new installation or container. | ADR-016 |
| P-02 | Synthetic issuer | **Minimal in-repo issuer** (`tools/synthetic_issuer`) with the persona selector on the issuer page. Alternative: a third-party mock OIDC container. | Exercises the real code + PKCE path. Full control of claims for sentinel and negative tests. No new infrastructure. Clarifies frontend-architecture's "BFF offers a synthetic user selector". |
| P-03 | Database, schema and credential configuration | **Settled by owner (revision 2):** `APP_DATABASE_URL`, database `Call360_db` (schema `callbacksurvey`), test `callbacksurvey_test`, user `callbacksurvey_user`, schema `callbacksurvey`, one credential, no provisioning (§6.1) | ADR-016 |
| P-04 | First administrator bootstrap | Operator CLI, allowed only while no active PLATFORM_ADMIN exists; SYSTEM actor; audited | **Spec gap:** the matrix has no way to grant the first `access.admin` |
| P-05 | Machine-credential recognition in CP-01 | Config placeholder `AUTH_MACHINE_CLIENTS` (client ID → synthetic source code), replaced by the CP-02 source registry | **Spec gap:** AC-F001-004 needs "mapped to a source" before the source registry exists |
| P-06 | Boot rejection logging | stderr only (`system.config_rejected`, `CONFIG_INVALID`); no DB write under untrusted config | Clarifies audit-integrity §7 |
| P-07 | Token-rejection audit volume | At most 1 event per reason per minute per process | Prevents audit flooding by anonymous traffic |
| P-08 | Denial-audit write failure | Still return 403 and log an error (the request is already denied) | Audited *reads* stay fail-closed (503) |
| P-09 | Rate limiting | In-process fixed window per principal/client; default 300/min, configurable | No Redis in CP-01. Multi-instance limits revisited when scaling (CP-09). |
| P-10 | Observability | Structured logs with correlation only; OpenTelemetry deferred to CP-09 | No monitoring infrastructure (ADR-015) |
| P-11 | Secret scanning tool | detect-secrets (Python, through uv) in both repos | No extra binary; local only |
| P-12 | Runtime pins | Node.js Active LTS (not local 25.x); Next.js latest stable major at CP-01A; the owner's existing PostgreSQL (≥ 14) | Reproducibility |
| P-13 | Specs revision pin | The owner commits the specs working tree before CP-01A; `SPECS_REVISION` records that commit. Agents do not commit. Fallback: record the tree hash. | Traceability of what CP-01 implements |
| P-14 | OIDC/session implementation | openid-client + custom PostgreSQL session store, rather than Auth.js | Exact conformance to ADR-012 (server-side tokens, `__Host-` cookie, header-token CSRF) |
| P-15 | CSP | Strict CSP with per-request nonce through Next.js middleware | Defence in depth for the admin UI; small complexity cost |
| P-16 | Migration downgrades | Implement `downgrade()`, allowed only against the validated test schema `callbacksurvey_test`; development stays forward-only | Needed to prove a fresh migration (AC-F001-009) without creating or dropping databases |

### 17.2 Risks
| Risk | Mitigation |
|---|---|
| CP00-001 remains unresolved | No CP-01 dependency on the prototype or its credential. Exception limited to CP-01/CP-02 synthetic development. Remediation is still required before SPIKE-01. |
| `__Host-`/Secure cookie behaviour on `http://localhost` varies by browser | Acceptance runs on Chromium (Playwright). Use `localhost`. Document browser support for local use. |
| Shared database credential (ADR-016): no DB-level privilege isolation; the owner can bypass audit triggers | Stated explicitly in the evidence; hash-chain verification detects inconsistent tampering; least privilege and anchoring are CP-09 production blockers |
| Shared test database | Advisory-lock serialisation; guarded controlled cleanup; tests fail if it is unavailable |
| Single audit-chain contention | Measured in CP-01C; ADR-014 permits partitioning if needed |
| Schemathesis gaps for OpenAPI 3.1 features | Hand-written contract cases for gaps; route-inventory test |
| Specs working tree uncommitted | P-13 |
| Production security decisions outstanding (OD-001 IdP and session values, OD-013 anchoring, OD-014 group-SoD residual risk) | Explicitly out of CP-01 scope; revisited before production (CP-00 condition 7) |
| Hand-built OIDC/session code is security-sensitive | Certified RP library for protocol handling; focused unit tests; minimal custom surface |

### 17.3 Blockers
There are **no specification blockers.** Start of CP-01A requires:
1. owner approval of this plan, including P-02 and P-04..P-16 (P-01 and P-03 are settled);
2. `Call360_db` with schemas `callbacksurvey` and `callbacksurvey_test` available, with `APP_DATABASE_URL` set locally, and Node.js Active LTS installed;
3. preferably, an owner commit of the specs working tree (P-13).

## 18. Definition of done
**Per batch:**
- the scope matches the batch exactly;
- the mapped ACs are demonstrated by locally run tests;
- `make check` and `pnpm check` exit 0 (plus `pnpm e2e` from CP-01D);
- no new secrets, PII or credentials;
- the migration round-trip on `callbacksurvey_test` passes and `alembic check` is clean; no test touched schema `callbacksurvey`;
- an evidence note is written.

**CP-01 as a whole:**
1. AC-F001-001..024 are demonstrated with TC evidence from local runs on a clean checkout.
2. The CP-01 gate in [CP-01.md](../checkpoints/CP-01.md) is satisfied: NFR mapping, measured audit latency, secret scan, independence (no AI, telephony, real data or prototype access), and contract conformance.
3. Nothing outside CP-01 scope is implemented. There is no TaskIQ, Redis, CI/CD or other infrastructure.
4. The proposed acceptance record is written in `08-delivery/acceptance-evidence/CP-01/`, with the exact commands, versions, specs revision and known limitations.
5. The owner explicitly accepts. The agent never marks CP-01 accepted.

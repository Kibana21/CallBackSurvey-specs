# CP-01 progress evidence (SUPERSEDED)

> Superseded by [CP-01-acceptance-proposed.md](CP-01-acceptance-proposed.md), which records the final runs against the real database. Kept for history.

## Original note — batches B–G implemented; database-dependent verification pending

Date: 31 Dec 2026 · Local execution only (ADR-015) · **Status: in progress. CP-01 is not complete and not proposed for acceptance.**

## Blocking input required from the owner
Database-dependent tests have **not been run**, because no local configuration exists yet: there is no `.env.local` in either repository and `APP_DATABASE_URL` is not set. No database was contacted, nothing was provisioned, and no credentials were read or generated.

## Owner-directed change applied during implementation
ADR-016 was amended (31 Dec 2026):
- database `Call360_db`, application schema `callbacksurvey`;
- tests use schema `callbacksurvey_test` in the same database (the owner chose this over a separate test database);
- schema names are fixed in code, and every connection pins `search_path` to exactly one schema.

The guards verify `current_database()`, `current_schema()` and a loopback server address on the live connection before any test migration, downgrade, cleanup or trigger change. They reject the URL parameters `host`, `hostaddr`, `port`, `dbname`, `service`, `servicefile`, `target_session_attrs` and `options`, and the environment variables `PGHOSTADDR`, `PGSERVICE` and `PGSERVICEFILE`. The specs, plan, AC/TC-F001-009/010/015/016 and the repository instructions were updated to match.

## Results actually executed
| Repository | Command | Result |
|---|---|---|
| backend | `uv run ruff check .`; `ruff format --check` | All checks passed |
| backend | `uv run mypy` (strict, 113 files incl. migrations, tools) | No issues |
| backend | `uv run pytest -m "not db"` | **105 passed, 82 deselected** (database tests, not run) |
| frontend | `pnpm typecheck`, `pnpm lint --max-warnings=0`, `prettier --check` | Pass |
| frontend | `pnpm test` (Vitest) | **43 passed** |
| frontend | `pnpm build` (Next.js 16.5.3 production build) | Pass; all CP-01 routes built; `proxy.ts` active |
| frontend | `pnpm e2e` (Playwright) | **Not run** (needs database + `.env.local`) |
| backend | `make check` / full `pytest` | **Not run to completion** (database tests need configuration) |

## Acceptance-criteria status
| AC | Implementation | Verification status |
|---|---|---|
| 001 | Token validation (`identity/tokens.py`), `authenticate` | Unit: 5 invalid variants + malformed/alg — **pass**. API sweep over all StaffOIDC operations: written, **pending DB** |
| 002 | `require()` + `access.denied` audit | **Pending DB** |
| 003 | `scope.py`, `policy.py` | Unit decision table (17 cases + object check) — **pass**; HTTP 404 — pending DB |
| 004 | Fail-closed `credentials.py` | Unit classification matrix incl. ambiguous/unknown → unrecognised — **pass**; API sweep — pending DB |
| 005 | `seed_v1.py`, migration 0002 | Specs markdown = seed (259 cells, catalogue, SoD, mutation check) — **pass**; DB leg — pending |
| 006 | `/api/v1/me` | Pending DB |
| 007 | create assignment + SoD-001..003 + advisory lock | Unit SoD table — **pass**; API scenarios + concurrency — pending DB |
| 008 | revoke | Pending DB |
| 009 | migrations 0001–0005, env.py guard | Downgrade refusal before connecting — test written; round-trip + `alembic check` — **pending DB** (drift between hand-written migrations and models unverified until then) |
| 010 | `core/dbtarget.py`, harness | URL/env/identity guards (15 cases) and static scan — **pass**; unavailable-DB fails-not-skips — **pass** (process test); live identity — pending DB |
| 011 | config, preflight | **Complete** (API and BFF, 3 variants each, port unbound) |
| 012 | redaction, sentinel | Unit redaction — **pass**; suite-wide DB/audit scan — pending DB |
| 013 | `/health/*` | Outage test via TCP proxy written — pending DB |
| 014 | correlation | Header/problem/log — **pass**; audit sink — pending DB |
| 015 | triggers (migration 0004) | Pending DB |
| 016 | writer, verifier | Pure tamper detection (altered, deleted, swapped, truncated, head, checkpoint) — **pass**; 50-writer concurrency + owner-bypass tamper — pending DB |
| 017 | audited search, fail-closed | Pending DB |
| 018 | problem handlers | Unit matrix — **pass**; full operation matrix — pending DB |
| 019 | cursor pagination | Unit cursor — **pass**; concurrent-insert paging — pending DB |
| 020 | rate limiter | Unit (fake clock) — **pass**; API 429 — pending DB |
| 021 | BFF auth/session, forbidden page | Unit (returnTo, crypto, tamper) — **pass**; Playwright 5 flows — pending |
| 022 | CSRF guard | Unit (Origin + token, 5 cases) — **pass**; Playwright — pending |
| 023 | accessible screens | Build passes; axe + keyboard Playwright — pending |
| 024 | local gates | Partial (non-DB gates pass) |

## Deviations recorded
1. **Contract testing is hand-written, not schemathesis.** Route inventory = contract, and responses are validated against the specs' schemas with jsonschema. This is deterministic, with no fuzzing dependency; schemathesis was removed.
2. **`python-multipart` added as a dev-only dependency.** It is required for form parsing by the local/test synthetic issuer and is not shipped.
3. **Staff tokens require positive identification** (client in `AUTH_STAFF_CLIENTS`, no `callbacks.*` scope), per the owner's fail-closed clarification. Everything else is UNRECOGNISED → 401.
4. **Next.js 16 uses `src/proxy.ts`** (formerly middleware) for the CSP nonce and security headers. `upgrade-insecure-requests` and HSTS apply only outside local/test.
5. **The `role_code` list filter is now an enum**, to match the contract; the type check caught the mismatch.
6. **The synthetic persona selector lives on the issuer page** (P-02 clarification).

## What the owner needs to provide (no provisioning by the agent)
1. Schema `callbacksurvey` (exists, per the owner) and a manually created schema `callbacksurvey_test` in `Call360_db`, both usable by `Call360_db_user`.
2. `CallBackSurvey-backend/.env.local` from `.env.example`, containing `APP_DATABASE_URL`, `SYNTHETIC_ISSUER_BFF_CLIENT_SECRET` (≥ 16 characters) and `SYNTHETIC_ISSUER_MACHINE_CLIENTS`.
3. `CallBackSurvey-frontend/.env.local` from `.env.example`, containing the same `APP_DATABASE_URL`, `OIDC_CLIENT_SECRET` equal to the backend's `SYNTHETIC_ISSUER_BFF_CLIENT_SECRET`, and `BFF_SESSION_KEY` (print one with `pnpm gen:key`).

Then the agent runs, in order:
- `make db-check`
- `make check` (full backend suite against `callbacksurvey_test`)
- `pnpm check`
- `pnpm e2e`

The agent then completes CP-01G evidence and the proposed acceptance record.

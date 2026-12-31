# CP-01A evidence — Repository scaffolding and local development foundation

Date: 31 Dec 2026 · Executed locally (ADR-015) · Specs: base `551646c`, tree `db7d4b68…` plus recorded amendments · Status: **batch exit criteria met** (agent assessment; the owner accepts CP-01 as a whole)

## Delivered
- **Backend** (`CallBackSurvey-backend`):
  - project configuration: `pyproject.toml`, `uv.lock`, `.python-version` (3.12), `Makefile`, `.env.example` (placeholders only), `.gitignore`, `.secrets.baseline`, `SPECS_REVISION`;
  - core modules: `core/config.py` (fail-closed `APP_ENV` validation; errors carry field names only), `core/logging.py` (structlog JSON for structlog **and** stdlib loggers, with a redaction processor), `core/correlation.py`, `core/errors.py` (problem+json; 404/405 → NOT_FOUND), `core/clock.py`, `core/ids.py`;
  - API layer: `api/middleware.py` (415 guard, access log without query, headers or bodies), `main.py` (app factory; docs only in local/test), `cli/__main__.py` (`serve`, `check-config`; exit 78 `CONFIG_INVALID` before binding a port);
  - `scripts/check_dependencies.py` (forbidden AI, telephony and queue packages).
- **Frontend** (`CallBackSurvey-frontend`):
  - Next.js 16.5.3 + React 19.3.1 + TypeScript 5.9.3 (strict);
  - Node **26.15.1 LTS pinned project-locally** through pnpm `devEngines.runtime` (no system change; the local Node 25 is not used);
  - `config/env-schema.mjs` (shared fail-closed schema; names and codes only), `scripts/preflight.mjs` (gates `dev`/`start`), `scripts/gen-api.mjs`, `scripts/gen-key.mjs` (prints only), `scripts/secret-scan.mjs`, `scripts/check-dependencies.mjs`;
  - ESLint (Next.js core-web-vitals + TypeScript), Prettier, Vitest, Playwright config;
  - API types generated from the specs `openapi.yaml` (`src/lib/api/schema.d.ts`).

## Commands and results (actual)
| Repository | Command | Result |
|---|---|---|
| backend | `make check` (ruff check + format check, `mypy --strict` on 41 files, dependency allowlist, detect-secrets, pip-audit on locked requirements, ruff `S`, pytest) | **exit 0**; pytest **23 passed**; mypy "no issues"; pip-audit "No known vulnerabilities found"; allowlist ok (91 distributions) |
| frontend | `pnpm check` (gen:api, eslint `--max-warnings=0`, prettier check, `tsc --noEmit`, vitest, allowlist, `pnpm audit --audit-level=high`, secret scan) | **exit 0**; vitest **11 passed**; "No known vulnerabilities found"; allowlist ok (533 packages) |

## Versions
- **Tooling:** Python 3.12.12 (uv-managed), uv 0.10.0, Node 26.15.1 (pnpm-managed), pnpm 11.5.2.
- **Backend:** fastapi 0.170.8, pydantic 2.14.4, sqlalchemy 2.1.10, psycopg 3.3.11, alembic 1.20.1, pyjwt 2.15.1, structlog 26.1.0, rfc8785 0.1.4, pytest 9.2.0, mypy 2.5.0, ruff 0.17.8, pip-audit 2.10.1, detect-secrets 1.5.0.
- **Frontend:** next 16.5.3, react 19.3.1, openid-client 6.9.1, pg 8.23.1, zod 4.6.7, openapi-fetch 0.17.0, vitest 5.1.2, @playwright/test 1.66.1, @axe-core/playwright 4.14.1, eslint 9, typescript 5.9.3, openapi-typescript 7.13.0.

## Acceptance-criteria progress
| AC | Evidence in this batch |
|---|---|
| AC-F001-011 | **API:** 3 variants (synthetic enabled, synthetic issuer trusted, secret missing) exit 78 with `CONFIG_INVALID`, the secret sentinel is absent from output, and the port is unbound (`tests/process/test_boot_refusal.py`). **BFF:** the same 3 variants through `preflight && next start` exit 78 with the port unbound (`tests/process/preflight.test.ts`). Config unit tests cover staging and production. **Complete for both processes.** |
| AC-F001-014 | Correlation ID echo, generation for invalid or missing values, and propagation to the response header, problem body and log line (`tests/unit/core/test_correlation_and_problems.py`). The audit sink follows in CP-01C/E. |
| AC-F001-018 | 400/415/422/404/500 problem matrix with no stack trace, SQL or paths, and `errors[].pointer` without values (unit level). The full operation matrix follows in CP-01G. |
| AC-F001-012 | Redaction unit test (sentinel in sensitive keys, a database URL password, bearer tokens). The suite-wide scan follows in CP-01G. |
| AC-F001-024 | Both local gate commands exist and exit 0 (they grow each batch). |

## Deviations, decisions and limitations
1. **TypeScript 5.9.3 instead of the latest 7.x, and ESLint 9 instead of 10.** `eslint-config-next` and `typescript-eslint` require TypeScript < 6.1 and ESLint ≤ 9, and openapi-typescript requires TypeScript 5.x. This is a version pin within the approved stack, not a new dependency.
2. **openapi-typescript 7.13.0 is in maintenance mode** (no further updates or security fixes). It is a dev-time code generator only; nothing is shipped at runtime. It is retained as approved (P-14 context); flagged as a risk to revisit if a vulnerability is reported.
3. Secret scan: the lockfile is excluded from detect-secrets because package integrity hashes are high-entropy by design. Five baseline entries were reviewed and marked non-secret: the specs tree hash, a test sentinel and placeholder passwords in test URLs.
4. 405 responses are mapped to 404 `NOT_FOUND`, staying within the contract's problem-code catalogue and avoiding method enumeration.
5. **`APP_DATABASE_URL` is not set in the local shell and no `.env.local` exists**, so database-dependent work (CP-01B onward) needs owner configuration before it can execute. No database was contacted.

# ADR-001 — Python backend and Next.js frontend

Status: Proposed — owner direction received 31 Dec 2026 (retain stack); formal acceptance pending at CP-00 sign-off. Needed by CP-01.

## Context
Existing Gemini Python prototype and user requirement; typed API and tests.

## Decision
Python **3.12** (pinned in `pyproject.toml` and CI) with FastAPI, Pydantic v2, SQLAlchemy 2 (async) + Alembic, uv; PostgreSQL; Next.js/React TypeScript frontend acting as BFF (ADR-012). Upgrading the pinned Python version is a deliberate change validated against provider SDK compatibility (the prototype ran on CPython 3.14; compatibility of any Gemini SDK used in the adapter is checked in SPIKE-01).

## Alternatives considered
Node-only or multiple language services; unpinned "3.12+".

## Consequences
Minimise polyglot runtime; one pinned interpreter across dev/CI/prod.

## Verification
CP-01 fresh-environment boot and CI on the pinned version; document accepted rationale, owner, date and any new risks before implementation.

# ADR-001 — Python backend and Next.js frontend

Status: **Accepted** — CP-00, 31 Dec 2026, with conditions ([acceptance record](../08-delivery/acceptance-evidence/CP-00-acceptance.md)).

## Context
Existing Gemini Python prototype and user requirement; typed API and tests.

## Decision
Python **3.12** (pinned in `pyproject.toml` and `.python-version`) with FastAPI, Pydantic v2, SQLAlchemy 2 (async) + Alembic, uv; PostgreSQL; Next.js/React TypeScript frontend acting as BFF (ADR-012). Upgrading the pinned Python version is a deliberate change validated against provider SDK compatibility (the prototype ran on CPython 3.14; compatibility of any Gemini SDK used in the adapter is checked in SPIKE-01).

## Alternatives considered
Node-only or multiple language services; unpinned "3.12+".

## Consequences
Minimise polyglot runtime; one pinned interpreter across local development, test and any future environment.

## Verification
CP-01 fresh-environment boot and the local quality gate (ADR-015) on the pinned version; document accepted rationale, owner, date and any new risks before implementation.

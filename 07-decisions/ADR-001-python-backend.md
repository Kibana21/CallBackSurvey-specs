# ADR-001 — Python backend

Status: Proposed — owner acceptance pending. Needed by CP-01.

## Context
Existing Gemini Python prototype and user requirement; typed API and tests.

## Decision
Python 3.12+ with FastAPI, Pydantic, SQLAlchemy 2 and uv; Next.js/TypeScript frontend.

## Alternatives considered
Node-only or multiple language services.

## Consequences
Minimise polyglot runtime; Python version and SDK compatibility validated at CP-01.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.

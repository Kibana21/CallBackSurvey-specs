# ADR-008 — Hybrid structured survey

Status: Proposed — owner acceptance pending. Needed by CP-03.

## Context
Structured compliance plus natural interaction.

## Decision
Reusable blocks, typed variables, flow states, allowed tools and scoped prompt compiler. Blocks are composed into a survey at authoring time; the composed survey version is staged, tested and approved as a whole. **Case assignment selects an approved, active survey version** and never composes blocks at runtime; conditional applicability may execute within the approved survey. Prompt-driven future programs cannot bypass gates. (Owner direction 31 Dec 2026.)

## Alternatives considered
Pure prompt; rigid IVR scripts; per-case dynamic block composition at assignment (rejected: produces untested, unapproved graph variants).

## Consequences
Compiler lint, staging tests and access policy; no arbitrary executable code.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.

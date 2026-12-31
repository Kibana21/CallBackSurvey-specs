# ADR-005 — Python conversation engine

Status: Proposed — owner acceptance pending; **finalised only after SPIKE-01** (Gemini Live feasibility). Needed by CP-04.

## Context
Prototype showed skipped identity and noisy answers. Prompt alone not enough.

## Decision
Deterministic backend state transitions, validated tools and mandatory gates; model handles speech and semantic candidates.

## Alternatives considered
Large prompt only; fully autonomous agent.

## Consequences
Typed graph/predicate DSL and test harness; speech still requires evaluation and provider controls. If SPIKE-01 shows mid-session instruction/tool updates are unsupported or unreliable, the fallback (e.g. session re-establishment per state, or a single session with backend-filtered tool results) must be selected and tested before CP-04 elaboration.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.

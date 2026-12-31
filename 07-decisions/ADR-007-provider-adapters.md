# ADR-007 — Provider adapters

Status: Proposed — owner acceptance pending; informed by SPIKE-01 results. Needed by CP-05.

## Context
Reuse existing demo and maintain provider neutrality.

## Decision
Gemini Live browser first; provider/transport capability interface; OpenAI Realtime/GPT-Live/chained optional later.

## Alternatives considered
Rewrite demo with new provider; ADK business workflow.

## Consequences
Capability differences explicit; fallback requires testing, no silent switching.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.

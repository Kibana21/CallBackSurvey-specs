# ADR-009 — Evaluation and human outcomes

Status: Proposed — owner acceptance pending. Needed by CP-06.

## Context
Rule inputs themselves can be wrong; prototype outcome threshold alone insufficient.

## Decision
Separate technical/conversation/business statuses; semantic classification with validated evidence, Python rules, human decisions separate. Human closure pilot default.

## Alternatives considered
LLM returns one category; auto-close every PASS.

## Consequences
Must approve rules, quality thresholds and PASS closure policy with compliance.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.

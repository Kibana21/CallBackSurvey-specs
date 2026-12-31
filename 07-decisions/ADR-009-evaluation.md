# ADR-009 — Evaluation and human outcomes

Status: Proposed — owner acceptance pending. Needed by CP-06.

## Context
Rule inputs themselves can be wrong; prototype outcome threshold alone insufficient.

## Decision
Separate case lifecycle, attempt lifecycle/dispositions, survey run status, automated business outcome, case effective outcome and human review decisions (state-machines.md). In-call AI flags are **candidates** that may only drive bounded conversation behaviour; automated post-call evaluation is the authoritative automated classification, with Python rules over validated evidence-linked findings; human review decisions are separate records that resolve findings without altering automated results. Later incomplete attempts never erase earlier unresolved validated findings. Human closure pilot default. (Owner direction 31 Dec 2026.)

## Alternatives considered
LLM returns one category; auto-close every PASS.

## Consequences
Must approve rules, quality thresholds and PASS closure policy with compliance.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.

# ADR-010 — Evidence at media boundary

Status: Proposed — owner acceptance pending. Needed by CP-05.

## Context
Browser upload may disappear; audit needs replay.

## Decision
Record permitted customer/agent tracks server-side, protect object store, timestamps and original response revisions. Explicit partial/missing evidence.

## Alternatives considered
Browser mixed upload only; overwrite responses.

## Consequences
Recording authorisation/retention policy and access constraints mandatory.

## Verification
Check the relevant checkpoint criteria, and document accepted rationale, owner, date and any new risks before implementation.

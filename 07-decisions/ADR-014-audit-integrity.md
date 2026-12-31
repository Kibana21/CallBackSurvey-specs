# ADR-014 — Append-only, hash-chained audit with independent anchoring

Status: **Accepted** — CP-00, 31 Dec 2026, with conditions ([acceptance record](../08-delivery/acceptance-evidence/CP-00-acceptance.md)). Independent anchoring mechanism remains OD-013 (production blocker).

## Context
NFR-AUD-001 requires tamper evidence; CP00-020 found no design.

## Decision
As specified in 02-architecture/audit-integrity.md: DB-enforced append-only table; SHA-256 hash chain over RFC 8785 canonical records; per-chain sequence serialised via a locked chain-head row in the same transaction as the business change; fail-closed writes; verification API/CLI; local checkpoints in CP-01; independent anchoring (KMS signature + independent WORM store or RFC 3161 timestamping) required before production.

## Alternatives considered
Plain append-only table; external audit SaaS only; database-level immutability features; per-row signatures.

## Consequences
In local development (ADR-016) append-only protection is trigger-based under a single shared credential. A privileged database owner can bypass the triggers or alter objects, so this provides tamper evidence through verification, **not** tamper-proof storage or privilege isolation. Role-based append-only grants and independent anchoring are required before production (CP-09). Serialised appends per chain (measured in CP-01; partition chains if needed); residual exposure window after last anchor.

## Verification
AC-F001-013..AC-F001-016; anchoring verified at CP-09.

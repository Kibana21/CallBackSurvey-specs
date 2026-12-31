# F002 — Acceptance criteria

Proposed, not executed. All criteria must be demonstrably satisfied and evidence linked from checkpoint record.

| ID | Requirement | Given / when / then acceptance scenario |

|---|---|---|
| AC-F002-001 | FR-INT-001 | Allowed source succeeds; unregistered/disabled/wrong program receives denial before write. |
| AC-F002-002 | FR-INT-002 | Missing variable, invalid type, unsupported program and malformed phone fail without partial row. |
| AC-F002-003 | FR-INT-003 | Concurrent identical POST yields one case and same ID; materially changed same key returns 409. |
| AC-F002-004 | FR-INT-004 | Inject transaction fault; assert no partial rows or orphan outbox; retry safely. |
| AC-F002-005 | FR-INT-005 | Check receipt status and zero dial events; source A cannot read source B; future result endpoint gated until CP-06. |

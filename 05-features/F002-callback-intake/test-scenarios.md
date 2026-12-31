# F002 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F002-001 | AC-F002-001 | Allowed source succeeds; unregistered/disabled/wrong program receives denial before write. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F002-002 | AC-F002-002 | Missing variable, invalid type, unsupported program and malformed phone fail without partial row. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F002-003 | AC-F002-003 | Concurrent identical POST yields one case and same ID; materially changed same key returns 409. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F002-004 | AC-F002-004 | Inject transaction fault; assert no partial rows or orphan outbox; retry safely. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F002-005 | AC-F002-005 | Check receipt status and zero dial events; source A cannot read source B; future result endpoint gated until CP-06. Capture observed outputs + DB/audit evidence where relevant. |

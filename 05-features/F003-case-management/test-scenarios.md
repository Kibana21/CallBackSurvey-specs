# F003 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F003-001 | AC-F003-001 | Filter by status/program/reference; stable cursor; source isolation; verify masked columns. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F003-002 | AC-F003-002 | Synthetic attempts display independent statuses; no-answer not marked completed. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F003-003 | AC-F003-003 | Reject illegal transitions/race; cancel READY case with reason; audit recorded. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F003-004 | AC-F003-004 | Proof of original context unchanged; unresolved case cannot start. Capture observed outputs + DB/audit evidence where relevant. |

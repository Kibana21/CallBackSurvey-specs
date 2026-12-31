# F008 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F008-001 | AC-F008-001 | Replay prior no-answer and disconnected cases; no attempts vanish. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F008-002 | AC-F008-002 | Abort browser midway; partial recording flagged and accessible only with evidence permission. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F008-003 | AC-F008-003 | Correct response gives original+latest; seek exact permitted offset; missing transcript marked. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F008-004 | AC-F008-004 | Unauthorized media denied; stale URL expires; ledger access event; timeline reconnect rehydrates. Capture observed outputs + DB/audit evidence where relevant. |

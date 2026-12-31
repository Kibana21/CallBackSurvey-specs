# F014 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F014-001 | AC-F014-001 | Provider sandbox/certified test call, correlated IDs, accurate no-answer/busy/voicemail, no real customers until signed off. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F014-002 | AC-F014-002 | Representative 8kHz/format tests as provider supports; no unsupported claim; network drop and replay. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F014-003 | AC-F014-003 | Negative call authorisation tests; duplicate event/dial reconciliation; staged load and signed go-live checklist. Capture observed outputs + DB/audit evidence where relevant. |

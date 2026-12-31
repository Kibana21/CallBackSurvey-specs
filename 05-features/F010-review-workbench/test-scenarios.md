# F010 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F010-001 | AC-F010-001 | Duplicate evaluation no duplicate open task; concurrent claim one owner; unauthorized denied. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F010-002 | AC-F010-002 | Override appends decision; original result/audio unchanged; audit actor/time. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F010-003 | AC-F010-003 | Reject missing reason/incomplete approval; re-call READY preserves prior findings; close emits event. Capture observed outputs + DB/audit evidence where relevant. |

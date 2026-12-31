# F004 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F004-001 | AC-F004-001 | Create draft and compose block, check missing refs and type validation; protected variables never in preview. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F004-002 | AC-F004-002 | Fixture with selected-client conditional, choices, numeric validation and branch test; no free-code evaluation. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F004-003 | AC-F004-003 | Reject invalid target/unreachable mandatory/duplicate ID/conflicting route; stage valid graph. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F004-004 | AC-F004-004 | Approve separately, test mutation denied and previous case assignment version unchanged. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F004-005 | AC-F004-005 | Render variables; validate required values; reject publish missing approval/evidence. Capture observed outputs + DB/audit evidence where relevant. |

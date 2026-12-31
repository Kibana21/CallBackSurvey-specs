# F006 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F006-001 | AC-F006-001 | Simulate attempted skip/finish before gate: rejected; valid route produces trace. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F006-002 | AC-F006-002 | Undefined placeholder, unavailable tool or access-before-gate rejected; no expected recall answer in model context. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F006-003 | AC-F006-003 | Wrong question/late request denied; duplicate returns same result; correction creates revision. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F006-004 | AC-F006-004 | Synthetic scenarios each route and trace; no unsupported promises or secret solicitation. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F006-005 | AC-F006-005 | Attempt premature completion and refusal-all; never PASS. Run expected transition tests deterministically. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F006-006 | AC-F006-006 | Text-simulator behaviour fixtures per BEH ID with deterministic assertions on transcript and tool order. Capture observed outputs + DB/audit evidence where relevant. |

# F007 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F007-001 | AC-F007-001 | Fake contract suite; unsupported capability blocks start; no key browser/network log. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F007-002 | AC-F007-002 | Test input format, resampling, barge-in and queue overflow; timestamps and no cross-call data. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F007-003 | AC-F007-003 | Force disconnect and timer; incomplete attempt retained; no orphan sessions; incomplete media visible. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F007-004 | AC-F007-004 | Fake clock ordered inactivity; 10 simultaneous synthetic browser sessions proposed; quota verified. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F007-005 | AC-F007-005 | Fake-clock and recorded-audio fixtures per BEH-020..BEH-026; verify no frames forwarded before start. Capture observed outputs + DB/audit evidence where relevant. |

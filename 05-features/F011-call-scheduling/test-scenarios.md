# F011 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F011-001 | AC-F011-001 | Fake clock tests boundaries/timezone, blocked contact, max attempts and expired SLA. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F011-002 | AC-F011-002 | Kill worker pre/post dial intent; duplicate queue message no extra dial; unresolved provider route manual. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F011-003 | AC-F011-003 | No answer retry; callback time confirmation; refusal suppress; active cancel reconcile; no outside window. Capture observed outputs + DB/audit evidence where relevant. |

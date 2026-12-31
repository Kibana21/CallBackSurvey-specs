# F001 — Test scenarios

Use fixtures/fake provider unless explicitly authorised. Verify persisted state, emitted events/audit and negative permissions, not only UI output.

| Test ID | Acceptance | Procedure / expected result |

|---|---|---|
| TC-F001-001 | AC-F001-001 | Authenticate synthetic dev identities, deny anonymous, wrong role/scope and service credential on staff route. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F001-002 | AC-F001-002 | Create mappings; prove denial, permitted action, change audit and independent evidence permission. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F001-003 | AC-F001-003 | Fresh migration and upgrade, test isolation, boot fail for prod dev-auth, secret sentinel not logged. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F001-004 | AC-F001-004 | Stop dependency; readiness fails gracefully; liveness remains meaningful; no connection string in response. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F001-005 | AC-F001-005 | Attempt mutation with app role; denial, permissioned query, evidence access event with safe reference. Capture observed outputs + DB/audit evidence where relevant. |
| TC-F001-006 | AC-F001-006 | Exercise bad input/expired session/unauthorised navigation; verify no raw exception and consistent error IDs. Capture observed outputs + DB/audit evidence where relevant. |

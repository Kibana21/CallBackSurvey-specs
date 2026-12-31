# Personas and responsibilities

Role codes, permissions, scopes and separation-of-duty rules: [access-control-model.md](../02-architecture/access-control-model.md).

| Role | Key jobs | Boundaries |
|---|---|---|
| Integration client | Submit/read its own cases, receive outcomes | No other source's records or internal audit |
| Operations officer | List cases, schedule test/authorised calls, investigate contact failures | Cannot edit published surveys or final findings without permissions |
| Survey maker | Define variables, questions, blocks, profiles, simulations and draft versions | Cannot approve own release |
| Survey checker | Review diffs, tests and approve activation | Cannot silently alter published definitions |
| Compliance reviewer | Read assigned/authorised case evidence, record findings, disposition and closure | Does not overwrite original AI assessment |
| Supervisor | Assign cases, approve specified review actions, manage escalation | Access scoped to authorised cases |
| Platform administrator | Configure roles, integration references, provider and operational limits | Evidence access not inherent |
| Auditor | Read permitted audit/evidence reports | No mutation |
| Customer | Receive a brief, transparent verification conversation | No access to internal scoring; right to decline/seek human handling |

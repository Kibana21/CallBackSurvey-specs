# Checkpoint acceptance record
Checkpoint: [ID]  
Date / approved by: [Owner]  
Specs revision and ADRs: [IDs]  
Backend/frontend revisions: [IDs or working tree references]  
Status: Proposed / Rejected / Accepted

| AC ID | Test ID / exact test command | Actual result | Evidence path | Pass/Fail/Not run |
|---|---|---|---|---|
| [ID] | [command] | [observed] | [path] | Not run |

## Scope and changes
[Delivered, not delivered, deferred, modified contracts/migrations]

## UI/UX compliance (checkpoints with frontend changes; [design-system.md §7 Governance](../../06-ui-ux/design-system.md#7-governance-mandatory-owner-direction-1-jan-2027) G-7)
- Screens added or changed, and the shared components and tokens reused: [list]
- Design-system extensions (G-5), with the §3/§4 update: [none / list]
- Design-system tests and `pnpm e2e` (zero CSP violations; axe serious/critical = 0): [commands and results]
- Screenshots captured and inspected (G-8): [path; viewports; states]
- VAC-01..VAC-10: [met / exceptions with owner approval]

## Risks and known flaws
[Unresolved decisions, limitations, regression results, security and test data status]

## Gate
Owner approval: [explicit decision/date]. Never report false pass or invented evidence.

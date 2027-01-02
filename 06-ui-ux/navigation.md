# Navigation

Visual and interaction design for every screen listed here is governed by [design-system.md](design-system.md) (authoritative; §7 Governance).

Revision 0.3.0 (CP-03A, 1 Jan 2027; for owner approval). Groups follow responsibilities (configuration-authoring.md §11.3). Every entry is shown only when its feature is delivered and the user holds the permission; gating is a usability aid and the backend remains the control. No CRM or customer-master navigation.

| Group | Entry | Permission | Delivered |
|---|---|---|---|
| Operations | Callback cases | `case.read` | CP-02 |
| Operations | New synthetic intake | `case.create` | CP-02 |
| Authoring | Survey Studio (surveys; conversation styles as a tab) | `survey.read` | CP-03 |
| Authoring | Module library | `survey.read` | CP-03 |
| Authoring | Survey selection (rules per program; simulator inside) | `program.read` (simulator: `assignment.simulate`) | CP-03 |
| Authoring | Conversation Playground (test a survey as a conversation; plain summary; business-readable conversation flow) | `call.test` to run a test; the conversation flow of a survey needs only `survey.read`; advanced inspection (raw workflow JSON, generated prompts, delivery modes, raw tool calls, technical trace) needs `config.admin` | CP-04 (approved design, 2 Jan 2027; **not delivered**) |
| Review | Approvals | `survey.read` (actions need `survey.approve` / `survey.activate`) | CP-03 |
| Program setup | Programs (customer fields, calculated fields) | `program.read` | CP-03 |
| Administration | Source systems; Roles & permissions; Role assignments; Audit search; Audit integrity | as CP-01/CP-02 | CP-01/CP-02 |

Later groups and entries (Call queue, Call history, Review workbench, Test Lab, voice/execution/evaluation profiles, dashboards, reporting, webhooks) are added at their checkpoints. "Question Library" in earlier drafts is the Module library (D3-01). There is no Script Studio.

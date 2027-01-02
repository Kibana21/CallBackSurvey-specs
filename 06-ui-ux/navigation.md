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
| Authoring | Conversation Playground (test a survey as a conversation; plain summary; business-readable conversation flow). **Delivered in CP-04 Milestone 3; refined at its closure (design-system §4.4: within a test, "Advanced testing" is a fourth tab shown only with the existing advanced permission)** | The entry is shown to anyone with `survey.read` (every role that may read surveys), because the conversation flow needs only that. Starting a test, and the recent-tests list, need `call.test`: without it the page offers the flow only. Advanced inspection (generated prompt and workflow JSON, delivery mode, technical responses, execution trace) needs `config.admin` as well and is not rendered without it. The service enforces all three |
| Review | Approvals | `survey.read` (actions need `survey.approve` / `survey.activate`) | CP-03 |
| Program setup | Programs (customer fields, calculated fields) | `program.read` | CP-03 |
| Administration | Source systems; Roles & permissions; Role assignments; Audit search; Audit integrity | as CP-01/CP-02 | CP-01/CP-02 |

Later groups and entries (Call queue, Call history, Review workbench, Test Lab, voice/execution/evaluation profiles, dashboards, reporting, webhooks) are added at their checkpoints. "Question Library" in earlier drafts is the Module library (D3-01). There is no Script Studio.

# Access-control model: permission catalogue and role × permission × scope matrix

**Status:** Proposed (v0.2.0). This resolves review findings CP00-037 and CP00-043. The role grants and separation-of-duty rules need owner, security and compliance approval (OD-014).

## 1. Principles
- Deny by default. Every API operation declares its required permission (`x-permissions` in `04-contracts/openapi.yaml`). An operation without a declaration is a contract defect.
- Permissions are granted only through **role assignments**. Each assignment binds a principal (user or IdP group) to one role within one **scope**. Roles are seeded from this document by migration. Roles are not editable at runtime in CP-01. Any change to a role definition is a specification and migration change.
- Staff and machine principals are disjoint. Machine principals (integration clients) hold OAuth scopes (`callbacks.write`, `callbacks.read`) bound to exactly one registered source, and **never** hold staff permissions. A machine credential presented to a staff route is rejected with `403 CREDENTIAL_TYPE_NOT_PERMITTED`.
- Privileged administration does not imply access to evidence, review or audit content.
- When a resource exists but is outside the caller's scope, return `404 NOT_FOUND`. A permission the caller lacks entirely gets `403 PERMISSION_DENIED`.
- Every denial on an authenticated request writes an `access.denied` audit event (see [audit-integrity.md](audit-integrity.md)).

## 2. Scope model
Scope dimensions (ADR-013):

| Dimension | Values | Notes |
|---|---|---|
| organisation | Exactly one configured enterprise organisation (`organisation_code`) | Always present. No cross-organisation administration. |
| market | List of `market_code`, or `null` = all markets | Initial market: SG. |
| program | List of `program_code`, or `null` = all programs | Applies once programs exist (CP-02/03). |
| source | List of `source_code`, or `null` = all sources | Applies to case and integration data. |

A permission check passes when at least one **active**, unexpired assignment grants the permission **and** the resource's attributes fall inside that assignment's scope. Resources that have no market, program or source attribute (role assignments, audit events, configuration) are checked against organisation only. If a resource is missing an attribute it should carry, the check evaluates to DENY, never to "match all".

Scope levels used in the matrix:
- **O**: organisation-wide; any assignment scope is ignored for this permission.
- **S**: limited to the assignment's market/program/source scope.
- **T**: object-level, and also limited to S. Applies only to review tasks or cases currently assigned to, or claimed by, the subject.
- **—**: not granted.

## 3. Permission catalogue
The full catalogue is seeded in CP-01. Permissions marked for later checkpoints exist in the catalogue from CP-01, but no endpoint uses them until their checkpoint.

| Permission | Allows | Enforced from |
|---|---|---|
| access.read | View roles, permissions, SoD rules and role assignments | CP-01 |
| access.admin | Create and revoke role assignments | CP-01 |
| audit.read | Query audit events | CP-01 |
| audit.verify | Run audit hash-chain integrity verification | CP-01 |
| source.read | View source registry entries | CP-02 |
| source.admin | Register, enable/disable sources and their identity bindings | CP-02 |
| case.read | List and view cases with masked context | CP-02 |
| case.read_context | View unmasked case context snapshot | CP-02 |
| case.create | Staff manual or synthetic intake where the program permits | CP-02 |
| case.cancel | Cancel, or request cancellation of, a case | CP-02 |
| case.reassign | Assign or reassign an approved survey version before the first attempt; re-evaluate pending cases | CP-03 |
| case.schedule | Schedule, reschedule or withdraw a due time | CP-08 |
| program.read | View program configuration and versions | CP-03 |
| program.edit | Edit and submit draft program configuration (customer fields, classification, calculated fields) | CP-03 |
| survey.read | View surveys, question modules, conversation profiles, versions, reviews and history | CP-03 |
| survey.edit | Create, edit and submit drafts of surveys and question modules | CP-03 |
| survey.approve | Approve or reject a pending **configuration version of any type** (program, module, profile, survey, rule set); never a version the subject authored (D3-03) | CP-03 |
| survey.activate | Publish an approved configuration version of any type (atomic supersession); retire; place or release a hold on, or withdraw, a survey version (D3-03) | CP-03 |
| profile.edit | Edit and submit draft conversation profiles (further profile types at later checkpoints) | CP-03 |
| assignment.edit | Edit and submit draft assignment rule sets and their test scenarios | CP-03 |
| assignment.simulate | Run the assignment simulator on synthetic inputs | CP-03 |
| call.test | Start or stop authorised synthetic test conversations: text tests in the Conversation Playground from CP-04, browser test attempts from CP-05. Synthetic and test configurations only (description extended by owner decision, 2 Jan 2027; role assignment unchanged; first used by the Conversation Playground in CP-04 Milestone 2/3, when the seeded catalogue entry is updated with it) | CP-05 |
| call.reconcile | Reconcile UNKNOWN attempts; record irrecoverable disposition | CP-05 |
| config.admin | Operational limits, provider/model configuration references | CP-05 |
| evidence.read | View transcripts, response revisions and evidence metadata | CP-05 |
| evidence.playback | Obtain short-lived playback grants for recordings | CP-05 |
| evidence.download | Download evidence exports | CP-05 |
| evaluation.read | View evaluation runs, findings and rule traces | CP-06 |
| evaluation.retry | Request evaluation retry or re-evaluation with reason | CP-06 |
| review.claim | Claim or release review tasks in scope | CP-06 |
| review.decide | Record review decisions on an assigned task | CP-06 |
| review.assign | Assign or reassign review tasks to others | CP-06 |
| review.close | Close a case after the required decisions exist | CP-06 |
| testlab.run | Run Test Lab suites against staging versions | CP-07 |
| report.read | View dashboards and reports | CP-09 |
| report.export | Export reports | CP-09 |
| webhook.admin | Register and manage webhook endpoints and secret references | CP-09 |

Machine OAuth scopes, which are not staff permissions: `callbacks.write` (submit requests for allowed programs) and `callbacks.read` (read own source's cases and results).

## 4. Roles
| Role code | Persona ([personas.md](../00-product/personas.md)) |
|---|---|
| OPERATIONS_OFFICER | Operations officer |
| SURVEY_MAKER | Survey maker |
| SURVEY_CHECKER | Survey checker |
| COMPLIANCE_REVIEWER | Compliance reviewer |
| SUPERVISOR | Supervisor |
| PLATFORM_ADMIN | Platform administrator |
| AUDITOR | Auditor |
| *(machine)* INTEGRATION_CLIENT | Integration client. OAuth scopes only; not assignable through role assignments. |

## 5. Role × permission × scope matrix
OPS = OPERATIONS_OFFICER, MKR = SURVEY_MAKER, CHK = SURVEY_CHECKER, REV = COMPLIANCE_REVIEWER, SUP = SUPERVISOR, ADM = PLATFORM_ADMIN, AUD = AUDITOR.

| Permission | OPS | MKR | CHK | REV | SUP | ADM | AUD |
|---|---|---|---|---|---|---|---|
| access.read | — | — | — | — | — | O | O |
| access.admin | — | — | — | — | — | O | — |
| audit.read | — | — | — | — | — | — | O |
| audit.verify | — | — | — | — | — | O | O |
| source.read | S | — | — | — | — | O | O |
| source.admin | — | — | — | — | — | O | — |
| case.read | S | — | — | S | S | — | S |
| case.read_context | — | — | — | T | S | — | — |
| case.create | S | — | — | — | — | — | — |
| case.cancel | S | — | — | — | S | — | — |
| case.reassign | — | — | — | — | S | — | — |
| case.schedule | S | — | — | — | S | — | — |
| program.read | S | S | S | — | S | — | S |
| program.edit | — | S | — | — | — | — | — |
| survey.read | S | S | S | S | S | — | S |
| survey.edit | — | S | — | — | — | — | — |
| survey.approve | — | — | S | — | — | — | — |
| survey.activate | — | — | S | — | — | — | — |
| profile.edit | — | S | — | — | — | — | — |
| assignment.edit | — | S | — | — | — | — | — |
| assignment.simulate | S | S | S | — | — | — | — |
| call.test | S | S¹ | S¹ | — | — | — | — |
| call.reconcile | S | — | — | — | S | — | — |
| config.admin | — | — | — | — | — | O | — |
| evidence.read | — | — | — | T | S | — | S |
| evidence.playback | — | — | — | T | S | — | S |
| evidence.download | — | — | — | — | S | — | — |
| evaluation.read | — | — | S¹ | T | S | — | S |
| evaluation.retry | S | — | — | — | S | — | — |
| review.claim | — | — | — | S | S | — | — |
| review.decide | — | — | — | T | T | — | — |
| review.assign | — | — | — | — | S | — | — |
| review.close | — | — | — | — | S | — | — |
| testlab.run | — | S | S | — | — | — | — |
| report.read | S | — | — | — | S | — | S |
| report.export | — | — | — | — | S | — | S |
| webhook.admin | — | — | — | — | — | O | — |

¹ Limited to staging/test configurations and synthetic test cases. Never production cases.

## 6. Separation-of-duty rules
Enforced when a role assignment is created (`409 SOD_CONFLICT`) and again at decision time:

| ID | Rule | Enforced |
|---|---|---|
| SOD-001 | A subject cannot hold SURVEY_MAKER and SURVEY_CHECKER with overlapping scope. At decision time, the approver of a version must differ from every author of that version and of every version bundled with it (all five configuration types). | Assignment: CP-01. Decision: CP-03. |
| SOD-002 | A subject cannot create or revoke role assignments for themselves, including through a group they belong to (`403 SELF_ASSIGNMENT_FORBIDDEN`). | CP-01 |
| SOD-003 | PLATFORM_ADMIN cannot be combined, for the same subject, with any role granting `evidence.*`, `review.*` or `audit.read`. | CP-01 |
| SOD-004 | Reviewer decisions never modify automated evaluation outputs; they are appended as separate review decisions. | CP-06 |

Group-based conflicts are checked against the group membership claims presented at sign-in. SoD rules for group assignments therefore cannot be fully guaranteed when the IdP manages group membership. The residual risk is recorded under OD-014.

## 7. Verification
CP-01 includes a generated **matrix-conformance test** (AC-F001-005). For every role × permission cell, the policy decision must equal this matrix, including the scope level. A change to this matrix without a matching change to the seed migration fails the test.

## 8. Source-system authorisation (CP-02; replaces the CP-01 `AUTH_MACHINE_CLIENTS` placeholder, P-05)
**Status:** final draft (CP-02A), owner approval pending with the CP-02A baseline (D-14 approved 31 Dec 2026).

1. **Registry.** A source system is a `source_systems` row (`source_code`, `source_type` API or MANUAL, `is_synthetic`, `active`, identity binding) plus `source_program_grants` rows (exact `program_code` + `market_code` pairs). No secrets or external connection details are stored. CP-02 registers synthetic sources only.
2. **Identity binding.** An API source is bound to exactly one machine credential, `(token issuer, client id)`, and the binding is unique. A binding equal to a configured staff client is rejected (`IDENTITY_BINDING_CONFLICT`). MANUAL sources have no binding: they are used only through staff `case.create`.
3. **Classification stays fail-closed.** For each request, bindings are looked up in the database with no cache, so a disable is immediate:
   - bound client → MACHINE (source id, code, active flag);
   - configured staff client without `callbacks.*` scopes → STAFF;
   - anything else, or a token that matches both → UNRECOGNISED → 401.

   `AUTH_MACHINE_CLIENTS` is retired. The API refuses to boot while it is set, and the owner removes it from the backend `.env.local` before batch CP-02B. There is never a period in which both mechanisms are trusted.
4. **Machine authorisation for each request.** All of the following must hold, otherwise the request is denied and audited:
   - scope `callbacks.write` (submit) or `callbacks.read` (read) is present (`PERMISSION_DENIED`);
   - the source is active (`SOURCE_INACTIVE`);
   - for intake, a grant for the **exact requested program + market** exists (`PROGRAM_NOT_PERMITTED`);
   - synthetic sources submit only to `test_only` program versions, and non-synthetic sources never to them (`PROGRAM_NOT_PERMITTED`).

   These checks precede replay detection.
5. **No impersonation.** The source is always the credential's bound source. Request bodies cannot name a source (`additionalProperties: false`). A source reads only cases with its own `source_id`; any other case is 404.
6. **Staff use of sources.** `source.read` (OPS S, ADM O, AUD O) and `source.admin` (ADM O) apply to the registry. For manual intake, the MANUAL source must be inside the caller's `source_codes` scope, and the program + market inside the caller's `case.create` scope. The eligible-program listing applies the same filters server-side.
7. **Synthetic-traffic identification** comes only from trusted configuration (`source_systems.is_synthetic`, `program_versions.test_only`); there is no client-supplied test flag. Cases inherit `is_synthetic`.
8. **Local bootstrap.**
   - `callbacksurvey seed synthetic` (local/test only) registers `SYNTH_SOURCE`, bound to the synthetic issuer's existing machine client, and `SYNTH_MANUAL`, both with grants for the seeded programs, and keeps the CP-01 persona assignments.
   - `callbacksurvey source register …` (audited as SYSTEM, local/test only for synthetic sources) adds further sources.
   - `callbacksurvey access bootstrap-admin` stays unchanged for the first administrator.

## 9. CP-03 notes (CP-03A, owner direction 1 Jan 2027)
- **No new roles or permission codes.** The role × permission matrix in §5 is unchanged; only the descriptions in §3 are widened (D3-03). The matrix-conformance test is unaffected.
- Scope: programs and rule sets are checked against market and program scope; surveys, modules and profiles carry a market and are checked against market scope; reviews, history, differences and holds inherit the scope of their artefact; case assignment commands and decisions inherit the case's scope. Out-of-scope resources return 404.
- The protected part of an assignment decision (condition-level detail) requires `case.read_context` and is audited; the summary requires `case.read`.
- Navigation groups follow responsibilities (configuration-authoring.md §11.3) and are a usability aid only.

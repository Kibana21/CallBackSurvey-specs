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
| case.reassign | Assign or reassign an approved survey version before the first attempt | CP-03 |
| case.schedule | Schedule, reschedule or withdraw a due time | CP-08 |
| program.read | View program configuration and versions | CP-03 |
| program.edit | Edit draft program configuration | CP-03 |
| survey.read | View surveys, blocks, profiles and versions | CP-03 |
| survey.edit | Create and edit drafts; freeze staging snapshots | CP-03 |
| survey.approve | Approve or reject a pending version | CP-03 |
| survey.activate | Activate an approved version (atomic supersession) | CP-03 |
| profile.edit | Edit draft voice/agent/execution/evaluation profiles | CP-03 |
| assignment.edit | Edit draft assignment rules | CP-03 |
| assignment.simulate | Run the assignment simulator on synthetic inputs | CP-03 |
| call.test | Start or stop authorised synthetic browser test attempts | CP-05 |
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
| SOD-001 | A subject cannot hold SURVEY_MAKER and SURVEY_CHECKER with overlapping scope. At decision time, the approver of a version must differ from every author of that version. | Assignment: CP-01. Decision: CP-03. |
| SOD-002 | A subject cannot create or revoke role assignments for themselves, including through a group they belong to (`403 SELF_ASSIGNMENT_FORBIDDEN`). | CP-01 |
| SOD-003 | PLATFORM_ADMIN cannot be combined, for the same subject, with any role granting `evidence.*`, `review.*` or `audit.read`. | CP-01 |
| SOD-004 | Reviewer decisions never modify automated evaluation outputs; they are appended as separate review decisions. | CP-06 |

Group-based conflicts are checked against the group membership claims presented at sign-in. SoD rules for group assignments therefore cannot be fully guaranteed when the IdP manages group membership. The residual risk is recorded under OD-014.

## 7. Verification
CP-01 includes a generated **matrix-conformance test** (AC-F001-005). For every role × permission cell, the policy decision must equal this matrix, including the scope level. A change to this matrix without a matching change to the seed migration fails the test.

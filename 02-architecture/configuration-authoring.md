# Configuration authoring architecture (CP-03)

**Status:** Revision 0.2.2 (1 Jan 2027): revision 0.2.1 with the owner's decisions at the close of Milestone 3 (§16: expected results of test examples, what the rules select against whether it can be used, publication checks reconciled with F-12, survey pick-lists, repeating groups in the simulator, verification retries in the preview). Revision 0.2.1: the owner-approved CP-03A baseline (0.2.0) with the corrections the owner directed at the close of Milestone 1: release evidence carries `test_only` (§2.5), retirement rules (§2.4), customer field order (§4.6), `ASN-005` reconciled with `ASN-015` and refinement F-12 (§8.3), and display names (§11.5). Original status: CP-03A baseline **for owner approval**. Architecture direction, ADR-006, ADR-008, D3-01..D3-18 and RS-1..RS-7 were approved in principle by the owner on 1 Jan 2027 with amendments, which this revision incorporates (summary in [CP-03-owner-decisions.md](../08-delivery/reviews/CP-03-owner-decisions.md)). Nothing here is implemented. It elaborates F004 and F005 and resolves the drafting parts of CP00-026, CP00-028 and CP00-029.

**Guiding principle (owner direction): simple by default, powerful when needed.** The backend keeps the full model described here. The frontend exposes it in business terms and hides what authors do not need (§11). Terms such as fact, pointer, hash, state and graph compilation are specification and backend vocabulary; they do not appear in the author-facing interface.

**Boundary.** CP-03 delivers *authoring, validation, governance and assignment*. It does not deliver the conversation engine, prompt compiler, model calls, audio or telephony (CP-04 onward). Where this document describes conversation behaviour, it describes what an author can configure and what the platform validates statically. How the engine executes it is finalised after SPIKE-01 (ADR-005).

## 1. Artefacts

Five versioned artefact types, all organisation- and market-scoped, all following one lifecycle (§2):

| Artefact | Identity | Version content (JSONB, ADR-017) | Edited with | Purpose |
|---|---|---|---|---|
| Program | `program_code` + market | `input_schema` (existing), `classification_map` (existing, derived), **`program_document`** (new: description, owner unit, tags, program context, derived facts) | `program.edit` | Business use case and its incoming payload contract |
| Question module | `module_code` + market | `definition_document` (`module-definition.v1`) | `survey.edit` | Reusable group of questions with applicability, routing and capture rules |
| Conversation profile | `profile_code` + market | `definition_document` (`conversation-profile.v1`) | `profile.edit` | Reusable persona, system instructions and standard handlers |
| Survey | `survey_code` + market (existing) | `definition_document` (`survey-definition.v2`; the column reserved in CP-02) | `survey.edit` | Composed questionnaire: the unit selected by assignment (ADR-008) |
| Assignment rule set | one per program version (existing) | `rule_document` (`assignment-rule-document.v2`), `test_scenarios` | `assignment.edit` | Selects the survey for a case |

One authoring environment, **Survey Studio**, covers surveys, the module library and conversation profiles. There is no separate "Script Studio". Programs and assignment rules have their own entries in the Design navigation group because different people own them.

Not in CP-03: voice profiles, model/provider configuration, execution tuning beyond the inactivity ladder and maximum duration, and evaluation rule execution. The survey carries *evaluation instructions* as authored content only; an evaluation profile type is introduced at CP-06.

## 2. Version lifecycle (CP00-026, ADR-006)

### 2.1 States
The CP-02 state column and guard triggers are kept and extended by one state.

| State | Owner-facing name | Content | Meaning |
|---|---|---|---|
| DRAFT | Draft | Mutable | Being edited by makers. At most one draft per artefact. |
| STAGING | *(not shown to authors in CP-03)* | **Immutable** | Frozen snapshot: validated with zero errors, dependencies resolved and pinned, content hash fixed. In CP-03 a version only passes through this state inside the atomic Submit command. It becomes a resting state when Test Lab (CP-07) runs against frozen snapshots. |
| PENDING_APPROVAL | Waiting for approval | Immutable | Waiting for a checker, with its release evidence. |
| APPROVED | Approved, not yet live | Immutable | Approved but not in use. Can be published at a chosen time. |
| ACTIVE | Live | Immutable | In use for new assignments. Exactly one per artefact (per program version for rule sets). |
| SUPERSEDED | Replaced | Immutable | Replaced by a later live version. Still valid for cases and surveys that pin it. |
| **REJECTED** (new) | Returned | Immutable | Refused by a checker. Kept for history; corrections are a new version. |
| **WITHDRAWN** (new) | Withdrawn | Immutable | A live or replaced version withdrawn because it is wrong (§12). Content is kept unchanged. Never assigned or executed again. |
| ARCHIVED | Archived | Immutable | Discarded draft, cancelled submission, or retired version. Cannot be pinned by new submissions. |

The second column is the only status vocabulary authors see. The full state history is available to governance users on the version history screen.

### 2.2 Transitions
| # | From → To | Command | Permission | Guards |
|---|---|---|---|---|
| L1 | — → DRAFT | Create draft (empty, or copied from any version) | edit permission of the type | No other DRAFT for the artefact |
| L2 | DRAFT → DRAFT | Save | edit | `row_version` matches (optimistic lock); actor added to the authors of the version |
| L3 | DRAFT → STAGING | Freeze (internal step of Submit in CP-03; no separate operation is exposed) | edit | Validation has zero errors (§8); dependencies resolved (§3.3); hashes computed; no other version of the artefact in STAGING, PENDING_APPROVAL or APPROVED |
| L4 | STAGING → PENDING_APPROVAL | Submit | edit | Change note present; required evidence present (§2.5) |
| **L3+L4** | DRAFT → PENDING_APPROVAL | **Submit for approval** (the one author-facing command) | edit | Runs L3 and L4 in **one database transaction**: authoritative validation, dependency resolution, graph compilation, hashing, evidence, review record, two lifecycle events and audit. If any step fails, nothing is committed and the draft is unchanged. A version with validation errors, including an invalid routing graph, can therefore never be frozen or submitted. |
| L5 | PENDING_APPROVAL → APPROVED | Approve | `survey.approve` | Approver is not an author of the version or of any version bundled with it (SOD-001 at decision time); `expected_content_hash` equals the stored hash |
| L6 | PENDING_APPROVAL → REJECTED | Reject | `survey.approve` | Comment required |
| L7 | STAGING, PENDING_APPROVAL → ARCHIVED | Cancel submission | edit | Comment required |
| L8 | APPROVED → ACTIVE (and prior ACTIVE → SUPERSEDED, atomically) | Publish | `survey.activate` | Publish checks (§2.4) pass at that moment |
| L9 | DRAFT → ARCHIVED | Discard | edit | — |
| L10 | APPROVED, ACTIVE, SUPERSEDED → ARCHIVED | Retire | `survey.activate` | Reason code; ACTIVE only if nothing active depends on it (§2.4) |
| L11 | ACTIVE, SUPERSEDED → WITHDRAWN | Withdraw an incorrect survey version (§12) | `survey.activate` | Surveys only; reason code and comment. Allowed even when rules select it. |

Rules:
- A frozen snapshot is never edited. Rework after a rejection or withdrawal is a **new draft copied from that version**, with a new version number (D3-02). The CP-02 trigger transitions `STAGING → DRAFT` and `PENDING_APPROVAL → DRAFT` are removed because they would let frozen content change under an existing version number.
- Every transition writes one `configuration_lifecycle_events` row and one audit event in the same transaction (§9).
- Author-facing actions are **Save draft**, **Preview** and **Submit for approval**. Authors never manage states by hand. STAGING remains a distinct state so that Test Lab (CP-07) can run against a frozen snapshot before submission.
- Program version and its initial rule set: Submit, Approve and Publish each act on both in one transaction (§2.4). There is never a moment in which one is approved or live without the other.
- Version numbers are allocated when the draft is created. Gaps (rejected, archived) are expected.

### 2.3 Maker-checker and separation of duties
- **Authors** of a version are all principals who created or saved it while in DRAFT (`configuration_version_authors`). For a copied draft, authorship starts again; the copied content's history remains on the source version.
- **No author can approve.** The approver must not be any author of the version, nor of any version in its bundle (L5). The publisher may be the approver (the role matrix gives both to SURVEY_CHECKER). A principal holding both maker and checker roles with overlapping scope cannot exist (SOD-001 at assignment time, CP-01), and L5 re-checks at decision time because group membership can change.
- **D3-03:** `survey.approve` and `survey.activate` govern approval and publishing of all five artefact types. No new permission codes or role-matrix changes are needed; the catalogue descriptions are widened from "a pending version" to "a pending configuration version".
- A rejected or withdrawn version shows the checker's comment to the makers.

### 2.4 Publish checks (activation scope, CP00-026)
Activation scope: one ACTIVE version per program (code + market), per module, per conversation profile, per survey, and one ACTIVE rule set per program version.

| Publishing | Check at publish time | On failure |
|---|---|---|
| Module or profile version | None beyond L8. Publishing makes it available to survey drafts. It changes **no** survey. | — |
| Survey version | For every ACTIVE rule set (of an ACTIVE program version) that can select this `survey_code`: the survey's input contract (§4.3) is satisfied by that program version's schema | 409 `PUBLISH_BLOCKED` with the incompatible programs listed |
| Rule set version | Every selectable `survey_code` that **has** a live executable version is compatible with the program version (input contract satisfied), and all saved test scenarios pass. A selectable survey that has no live executable version yet does not block publishing **when that was reviewed**: it raised warning ASN-015 at Submit, acknowledged by the maker and visible to the checker in the release evidence, and cases that would select it stay PENDING_ASSIGNMENT (`NO_ACTIVE_SURVEY_VERSION`) until such a version is published. A selectable survey that was live at the review and has since stopped being live (withdrawn, retired) was never reviewed in that state: publishing is refused (§16). | 409 `PUBLISH_BLOCKED` (incompatibility `ASN-005`, failing scenario `ASN-010`, unreviewed not-live survey `ASN-015`) |
| Program version | A rule set for this program version is APPROVED; it is published in the same transaction (**release bundle**). The rule-set checks above run against the new schema. | 409 `PUBLISH_BLOCKED` |

A program version and its first rule set form a bundle: they are submitted, approved and published together. Creating a program draft from an existing version offers **carry forward**, which copies the current ACTIVE rule document into a draft rule set for the new program version. If the schema change removed or retyped a variable that a rule uses, validation of the rule-set draft reports it and the maker fixes it before freezing. Later rule changes on a published program version are independent rule-set versions.

**Milestone order (owner refinement 12).** Programs and rule sets are delivered (M1) before executable surveys can be authored (M2). This needs no relaxation: a program version can be published with a rule set whose surveys are not yet executable, and its cases remain pending, exactly as the CP-02 service follow-up program behaves today. The seeded placeholder survey stays non-executable and can never be started; it is not given a definition, and no rule or setting makes a non-executable survey eligible for a call.

Retiring (L10) an ACTIVE survey is refused while an ACTIVE rule set can select it. Retiring an ACTIVE module or profile is allowed: it only prevents new freezes from pinning it. Surveys that already pin it are unaffected.

**Retiring a program version or rule set (owner correction, Milestone 1).** Retiring moves a version to ARCHIVED and does nothing else: no row is deleted or rewritten, cases keep their pinned versions and snapshots, and the version stays readable and reproducible. It is refused with `IN_USE` (the problem detail names the reason) while something still operates on the version:

| Version being retired | Refused while | Reason in the problem detail |
|---|---|---|
| Live (ACTIVE) program version | an active source is granted the program (its requests would be refused) | `ACTIVE_SOURCE_GRANT` |
| Live or replaced (ACTIVE, SUPERSEDED) program version | a case that is not closed or cancelled is pinned to it | `UNRESOLVED_CASES` |
| Live rule set | its program version is live | `LIVE_PROGRAM_VERSION` |
| Live rule set of a replaced program version | a case that is not closed or cancelled is pinned to that program version (it may still need the rule set to be assigned or re-checked, RS-2) | `UNRESOLVED_CASES` |
| Approved version that never went live | never refused; a bundled rule set is retired with its program version | — |

Retirement never reassigns, cancels or re-evaluates a case. To retire a live program, an administrator first withdraws the source grants (or deactivates the sources) and the remaining cases are closed or cancelled through their normal commands.

### 2.5 Release evidence (CP00-049, interim)
Submit (L4) stores an immutable evidence record with the review:
- the validation report (rule-set version of the linter, counts, every warning and its acknowledgement);
- the structural diff against the currently ACTIVE version, as a hash plus summary counts;
- for surveys: the resolved dependency list (module and profile versions with hashes) and the path summary (number of paths, mandatory questions per path);
- for rule sets: every saved test scenario with its expected and actual result (all must pass);
- authors, submitter, timestamps, content hash;
- the version's `test_only` flag (always true in CP-03), returned by the API as `ReleaseEvidence.test_only` and shown on the review screen: the approval is an approval of synthetic configuration and never a production or compliance approval (§7.5).

Runtime test evidence (text simulation at CP-04, Test Lab regression at CP-07) is added to this record when those checkpoints exist. CP-03 approval is therefore explicitly *static* approval, as CP-03.md allows.

## 3. Reusable module architecture (ADR-008)

### 3.1 Module
A module is an ordered list of **steps** with module-level settings:

| Field | Notes |
|---|---|
| `kind` | `OPENING`, `IDENTITY`, `STANDARD` or `CONCLUSION`. It determines where the module may be placed and which extra settings apply. |
| `applicable_if` | Optional condition (§6). When false at run time, the whole module is skipped and its questions are recorded NOT_APPLICABLE. A survey may add a stricter condition where it uses the module; it cannot relax the module's own. |
| `steps[]` | Questions and statements (§5) in asking order. |
| `gate` | IDENTITY modules only: `pass_when` (condition over the module's own answers), `max_attempts`, `on_fail` (`END_UNVERIFIABLE` or `HANDOFF`). |
| `agent_instructions[]`, `examples[]` | Guidance and sample exchanges that apply to the whole module. |
| `input_contract` | **Derived by the server**, not written by authors: every `input:` and `derived:` fact the module reads or substitutes, with the type the author's reference program gave it (§4.3). |

Modules do not contain other modules (one level of composition). Question keys are unique within a module.

### 3.2 Survey composition
A survey is: metadata, one pinned conversation profile, an ordered list of **sections**, exposure settings for variables (§4.4) and evaluation instructions (§7.4). Each section is either:
- a **module reference** `{module_code, version_no}` with an optional extra `applicable_if` and an `alias` (so the same module can be used twice; the alias prefixes its question keys), or
- an **inline module** defined in the survey for questions that are not worth reusing.

Placement rules: at most one OPENING section and it is first; at most one IDENTITY section and it precedes every STANDARD section; at most one CONCLUSION section and it is last. Greeting, disclosure and closing wording come from the conversation profile, so a survey needs no opening or conclusion section unless it asks questions at those points. A minimal survey is one section with one question.

Conditions exist at three levels and combine with AND: the module's own `applicable_if` (set in the library), the section's `applicable_if` (set where the survey uses the module, or on an inline section) and the question's `applicable_if`.

Keys are generated: survey codes from the survey name, section aliases from the section title, question keys from the question title. Authors can change an "answer name" in the advanced settings but never have to supply one. Duplicating a question or an inline section copies it with new keys; duplicating a module reference adds the same pinned version under a new alias. Reordering and duplication are draft edits with no special server operations.

### 3.3 Pinning (no silent change)
- References are always explicit version pins, in drafts too. There is no "latest" reference.
- **Freeze (L3) resolves the survey:** for each reference, the server copies the module version's content and its content hash into the survey's own `definition_document` (`sections[i].resolved`), does the same for the profile, compiles the state graph (§5.5) and computes `definition_hash` over the whole resolved document. The published survey is therefore **self-contained and immutable**. The engine will read one document (D3-04).
- `survey_module_refs` rows (survey version → module version, position) record the same pins relationally for "where used" queries and referential protection.
- A reference may pin a module version that is ACTIVE or SUPERSEDED at freeze time (SUPERSEDED gives a warning that must be acknowledged). DRAFT, STAGING, PENDING_APPROVAL, REJECTED and ARCHIVED versions cannot be pinned.
- Publishing module version *n+1* changes nothing in any survey. Surveys that pin version *n* show "newer version available" in their next draft. The author opens the module diff and chooses **Update pin**. That is an ordinary draft change that goes through validation, approval and publishing.
- Cases pin the survey version (`case_assignments`, CP-02) and therefore, transitively, every module and profile version. `configuration_hash` covers program version, survey `definition_hash` and rule-set hash.

## 4. Fact and variable registry (CP00-029)

### 4.1 Namespaces
Every fact a condition, route or substitution can use is **declared by a producer**. Validation rejects any reference to a fact that nothing produces. This removes the defect class of the old example (`greeting_done` was read but never set).

| Namespace | Example | Producer | Type source | Usable in |
|---|---|---|---|---|
| `input:` | `input:/policy/product_type` | The validated intake `variables` document | Program input schema leaf (JSON pointer) | Rules, derived facts, applicability, routes, substitution |
| `derived:` | `derived:risk_tier` | Program-defined derived fact (§4.2) | Its declared enum | Rules, applicability, routes |
| `case:` | `case:market_code`, `case:program_code`, `case:is_synthetic` | Platform | Fixed registry | Rules, applicability |
| `answer:` | `answer:replacement.downsides_explained` | An earlier question in the same survey | The question's answer type | Applicability, routes, gate conditions |
| `answer_status:` | `answer_status:premium_recall` | Platform, per question | `ANSWERED`, `DECLINED`, `UNCLEAR`, `NOT_APPLICABLE`, `NOT_ASKED` | Applicability, routes |
| `answer_match:` | `answer_match:reference_confirm` | Platform, for questions that define `expected` (server-side comparison; the expected value itself is never a fact the model or a condition value can read) | `MATCHED`, `MISMATCHED`, `NOT_COMPARED` | Gate conditions, routes, applicability |
| `gate:` | `gate:identity`, `gate:disclosure`, `gate:completion` | IDENTITY module gate; platform opening and completion gates | `PASSED`, `FAILED`, `NOT_EVALUATED` | Applicability, routes |
| `run:` | `run:language`, `run:clarifications_exhausted` | Platform (fixed registry, finalised at CP-04) | Fixed registry | Routes |

Assignment rules may use only `input:`, `derived:` and `case:` facts, because nothing else exists at intake.

### 4.2 Derived facts (configurable context, including risk profile)
A program version may define named derived facts in its `program_document`. Each is a **decision table**: an ordered list of `{when: condition, value}` rows over `input:` and `case:` facts, a declared enum of possible values, and a mandatory default (which may be the explicit value `UNRESOLVED`). Example: `derived:risk_tier` with values `STANDARD`, `ELEVATED`, `HIGH`.

- They are evaluated deterministically by the platform at intake. No model ever infers them (F005 scope).
- They are the supported way to express a risk profile when the source does not supply one. When the source does supply it, it is an ordinary `input:` enum variable. The platform has no built-in notion of "risk", "policy" or "product".
- Derived facts cannot reference other derived facts (no chains, so no cycles).
- **Classification.** Each derived fact declares an `x-classification`. It must be at least the highest classification of the inputs it reads (a tier computed from CONFIDENTIAL inputs is CONFIDENTIAL); it may be INTERNAL only when every input is INTERNAL (PRG-011). Derived values are never assumed to be INTERNAL.
- The evaluated value is recomputed from the snapshot when needed and is stored only in the protected part of the decision trace (§6.5).
- In the interface these are **calculated fields**.

### 4.3 Input contracts
Modules and surveys are not tied to one program version. Instead each frozen module and survey carries an `input_contract`: the list of `input:` and `derived:` facts it uses, each with `type`, `enum` values relied on (if any), and `needs_value` (true when used in spoken text or in a condition that has no handling for an absent value).

A program version **satisfies** a contract when every listed fact exists in its schema with a compatible type, every relied-on enum value is in the schema's enum, and every `needs_value` fact is `required` on every path from the root. Compatibility is checked when a rule set is frozen and again at every publish (§2.4). An incompatible pairing can never be selected for a case.

While drafting, the author picks a **reference program version** so the variable picker and the preview have a schema to work from. The choice is a drafting aid stored on the draft; only the derived contract is part of the frozen content.

### 4.4 Exposure of variables in conversation
Each `input:` variable a survey uses has an exposure level, stored in the survey:

| Level | Meaning | Default for classification |
|---|---|---|
| `IMMEDIATE` | May be spoken or given to the model from the opening | INTERNAL |
| `POST_VERIFICATION` | Only after `gate:identity` has passed | CONFIDENTIAL, PII |
| `BACKEND_ONLY` | Never spoken or given to the model; used only for server-side comparison and conditions | SENSITIVE_PII (forced), and any variable used as an expected answer |

**Program-level limits (owner refinement).** Program setup defines, per customer field, the most open exposure a survey may choose (`field_sharing_limits` in the program document; where none is given the default for the field's classification is the limit), and whether the program requires customer verification (`verification_required`, default true). A survey author can make sharing more restrictive but never more open than the program allows (SUR-028), and cannot remove or disable required verification (SUR-029). Changing a limit is a program version change with its own approval.

The gates are respected in three places: **validation** rejects wording that would expose protected fields before verification (SUR-015, SUR-030) and routes that bypass a gate; the **preview** walks the same compiled graph and therefore shows disclosure and verification before any protected detail; and the **runtime** (CP-04) must enforce the same gates in the backend, which is recorded as a requirement on the engine. Free-text wording that describes a purchase in words rather than through a field cannot be detected automatically: the purpose statement spoken before verification is flagged for the checker's explicit attention in the release evidence.

Validation: substituting a `BACKEND_ONLY` variable into any spoken text is an error; substituting a `POST_VERIFICATION` variable into text that can be reached before the identity gate is an error; raising a PII or CONFIDENTIAL variable to `IMMEDIATE` is a warning that the checker sees (for example, greeting the customer by name is a deliberate exposure that needs approval, BEH-002).

### 4.6 Order of customer fields (owner correction, Milestone 1)
Business users arrange customer fields and groups with Move up and Move down in Program setup. The order is **display order only**: it decides how fields are listed in the editor, on the manual request form, in previews, pickers and the case context, and it never changes a field's technical name, its validation or what a sending system sends.

- It is stored explicitly in the versioned program document: `field_order` maps a group (its data pointer; the top level is the empty pointer, the entries of a repeating group end in `/*`) to the ordered names of its fields. PostgreSQL JSONB does not keep property order, so nothing relies on it.
- The server applies the list whenever it serves an input schema (program versions, manual-intake programs, case context). Fields the list does not name follow in stored order, so program versions created before this correction behave exactly as before.
- It is part of the program version's content: copied into new drafts, frozen at submit, covered by the content hash, shown in the difference view, and immutable once published. The input schema and its hash do not change when only the order changes.
- A list that names a group or field that does not exist is an error (`PRG-004`).
- No relational column exists per business field.

### 4.5 Substitution
Text fields accept tokens of the form `{{input:/customer/name}}`, optionally with one formatter from a fixed list (`{{input:/policy/purchase_date|date_long}}`, `|date_short`, `|amount`, `|spell_out`). There are no expressions, no nesting and no code. Authors insert tokens from a picker; the editor shows them as chips. A missing optional value renders the author's `fallback` text for that token, or makes the containing step not applicable if no fallback is given. It never renders a placeholder such as "[unknown]" to a customer. Upstream values are treated as data, never as instructions (conversation-engine §Runtime 2); escaping is the compiler's responsibility at CP-04.

## 5. Survey definition (CP00-028)

Schemas: `survey-definition.v2`, `module-definition.v1`, `conversation-profile.v1`, `condition.v1` in [04-contracts/survey-schemas/](../04-contracts/survey-schemas/) (program document and rule document in [program-schemas/](../04-contracts/program-schemas/); examples in [examples/cp03/](../04-contracts/examples/cp03/)). This section explains them.

### 5.1 Step types
| Type | Answer value | Options | Notes |
|---|---|---|---|
| `YES_NO` | boolean | — | |
| `SINGLE_CHOICE` | one option value | 2–20 | Option `aliases` help recognition; they are not spoken |
| `MULTI_SELECT` | set of option values | 2–20 | `min_selected`, `max_selected`. Replaces the duplicate `MULTI_CHOICE` of the old schema |
| `NUMBER` | integer or decimal string | — | `number_kind`, `minimum`, `maximum`; decimals follow the ADR-017 string rule |
| `FREE_TEXT` | text summary | — | `max_length`; the verbatim wording stays in the transcript evidence |
| `STATEMENT` | none | — | Something the agent says (introduction, explanation). Never mandatory, never routed on |

Out of scope for CP-03: date, rating-scale and ranked-choice types (can be added as schema revisions).

### 5.2 Question fields
| Group | Fields |
|---|---|
| Identity | `key` (unique in module; stable across versions so answers can be compared), `title` (author-facing) |
| Wording | `prompt` (with substitution), `wording_mode` (`EXACT` must be said as written; `PARAPHRASE` natural wording allowed), `translations` (§7.3) |
| Requirement | `required` (mandatory or optional), `applicable_if` |
| Capture | Answer type and constraints; `expected` (optional server-side comparison with an `input:` fact: `EXACT`, `CASE_INSENSITIVE`, `NUMERIC_TOLERANCE`, `DATE`; the expected value is never revealed, BEH-005); `evidence_required` |
| Response handling | `clarification` (`max`, optional wording), `confirm_low_confidence`, `on_decline` (`CONTINUE`, `END_UNVERIFIABLE`, `HANDOFF`), `remedial` (approved explanation with its trigger condition, BEH-007) |
| Routing | `routes[]` (§5.3) |
| Guidance | `agent_instructions[]`, `examples[]` (sample customer/agent exchange pairs) |
| Evaluation | `rubric`: `satisfactory_when`, `concern_when`, `red_flag_when` (authored text for the evaluator), per-option `candidate_flag`, `indicator_tags[]` |

### 5.3 Routing
- **Default next:** the next applicable step in order, crossing into the next applicable section. Authors do nothing to get this.
- **Answer-specific and compound routes:** an ordered list of `{when: condition, go_to}` on a question. The first route whose condition is true is taken; otherwise the default. Conditions may use this answer, earlier answers, inputs, derived facts and gates, combined with all/any/not.
- `go_to` targets: a later step in the same module; `NEXT_SECTION`; a later section of the survey (inline modules and survey-level overrides only, because a reusable module cannot know its host survey); `CONCLUSION`; or a **terminal outcome**: `END_UNVERIFIABLE`, `END_REFUSED`, `HANDOFF`.
- **Forward only.** A route can never target an earlier step or section. The only repetition is bounded clarification. Every survey therefore terminates, and "bounded cycles" (FR-SUR-003) holds by construction (D3-05).
- A survey may override the routes of a referenced module's question in the reference (`route_overrides`), which is how module-internal exits are wired to survey sections. Overrides are part of the survey's diff and approval.

### 5.4 Conversation frame
The conversation frame is fixed by the platform and filled in by the profile and the survey:

`OPENING` (greeting → AI and recording disclosure → availability check) → `IDENTITY` (gate) → body sections → `CONCLUSION` → end.

Standard handlers can interrupt from any state: wrong number, callback request, refusal, opt-out, human handoff request, unsupported language, inactivity, maximum duration. Each ends the conversation through an approved message with a fixed conversation disposition from state-machines.md §2 (`WRONG_PERSON`, `CALLBACK_REQUESTED`, `REFUSED`, `UNSUPPORTED_LANGUAGE`, `UNRESPONSIVE`, `IDENTITY_UNVERIFIED`). Authors configure wording and guidance; they cannot remove a handler or change its disposition.

Three gates are backend-controlled and cannot be removed or bypassed by routing: `gate:disclosure` (passes when the disclosure has been delivered and the customer agrees to continue), `gate:identity` (the IDENTITY module's `pass_when`) and `gate:completion` (all applicable mandatory steps answered or explicitly declined per their `on_decline`). A survey without an IDENTITY section is allowed only when the profile sets `identity_verification: NOT_REQUIRED`, which is a warning the checker must acknowledge, and then no `POST_VERIFICATION` variable may be used.

### 5.5 Compiled graph
At freeze, and on demand for drafts, the server compiles the composition into an explicit graph: nodes (frame states, steps, handlers, terminals) and edges (default, route with its condition, applicability skip, gate pass or fail, decline, clarification limit). The graph is stored in the resolved document with a `compiler_version`. It is what the routing view draws, what the linter analyses, and what the engine will consume at CP-04. Authors never edit the graph directly and never write states or transitions by hand.

### 5.6 Preview
> **Two corrections authorised by the owner on 2 Jan 2027 (CP-04 Milestone 1 closure).** (1) A section or question whose condition depends on a calculated field that no rule resolved is reported as `CONDITION_UNKNOWN` ("could not be determined"), never as "does not apply": the preview uses the same lookup as survey selection and the conversation engine. (2) An answer to a question of the opening section that routes to the "customer declined" ending ends the preview at `NOT_AVAILABLE` ("not a good time") with that wording, because unavailability is not a refusal (CP-04 decision Q4-6). The preview still does not evaluate the completion check; that remains the one approved difference from a run.

The preview renders the composed survey for a **synthetic sample profile** that the author enters in a form generated from the reference program's schema (the CP-02 schema-form component). It shows, in order, what would be said and asked on the path that the sample profile and a chosen set of sample answers produce, with substitutions applied, and lists skipped modules and questions with the reason. `BACKEND_ONLY` values are never rendered; the preview shows a "backend-only" chip instead. The preview is computed on the server, stored nowhere and makes no model call. It is a static walk of the graph, not a simulation of model behaviour (that is the CP-04 text simulator).

## 6. Conditions and assignment rule semantics

### 6.1 Condition language (`condition.v1`)
One declarative language is used for derived facts, applicability, routes, gate conditions and assignment rules:

```json
{ "all": [
    { "fact": "input:/policy/product_type", "op": "eq", "value": "ILP" },
    { "any": [
        { "fact": "input:/selected_client", "op": "is_true" },
        { "fact": "derived:risk_tier", "op": "in", "value": ["ELEVATED", "HIGH"] } ] } ] }
```

Forms: `all` (AND), `any` (OR), `not`, a comparison leaf, and `{"always": true}`. Limits: depth ≤ 4, ≤ 50 leaves. There is no scripting, arithmetic, regular expression or function call.

| Fact type | Operators |
|---|---|
| string enum | `eq`, `ne`, `in`, `not_in` |
| string (free) | `eq`, `ne`, `in`, `not_in` (exact, case-sensitive) |
| integer, decimal | `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `between` (inclusive), `in` |
| boolean | `is_true`, `is_false` |
| date, date-time | `before`, `after`, `on_or_before`, `on_or_after`, `between` (fixed values only; no "today"-relative comparisons in CP-03) |
| array of scalars | `contains`, `contains_any`, `contains_all`, `is_empty`, `count_gte`, `count_lte` |
| array of objects | `any_item` and `all_items` with a nested condition over the item's fields, `is_empty`, `count_gte`, `count_lte` |
| any optional fact | `is_present`, `is_absent` |

Operators are type-checked against the fact's declared type when the artefact is validated. A comparison value must be valid for the fact (an enum member, within bounds).

**Decimals (D3-06).** Decimal business values are pattern-validated strings (ADR-017). To compare them numerically, the program schema marks the leaf with a new optional annotation `x-value-type: "decimal"` (meta-schema revision 1.1, backward compatible). Comparison uses exact decimal arithmetic, never floating point. Without the annotation a string leaf supports only string operators.

### 6.2 Three-valued evaluation
A comparison on a fact that has no value (optional and absent, or not yet produced) evaluates to **UNKNOWN**, not false. `is_present` and `is_absent` are always definite. `all` is FALSE if any operand is FALSE, otherwise UNKNOWN if any is UNKNOWN, otherwise TRUE; `any` is the dual; `not UNKNOWN` is UNKNOWN. Consumers decide what UNKNOWN means:
- applicability: UNKNOWN → treated as not applicable **and** reported by the linter at authoring time if it can arise from an optional input without an `is_present` guard (warning);
- routes: UNKNOWN → the route is not taken;
- assignment rules: see §6.3.

### 6.3 Assignment rule set (`assignment-rule-document.v2`)
```json
{ "allowed_survey_codes": ["PSV_ILP_NFTF", "PSV_GENERAL"],
  "explicit_request": "ALLOW_LISTED",
  "rules": [
    { "rule_id": "r-ilp-nftf", "name": "ILP sold non-face-to-face", "priority": 10, "enabled": true,
      "when": { "all": [ ... ] }, "then": { "survey_code": "PSV_ILP_NFTF" }, "on_unknown": "BLOCK" } ],
  "default": { "action": "ASSIGN", "survey_code": "PSV_GENERAL" } }
```

Version-1 documents (allow-list plus default, CP-02) remain valid and keep their behaviour, including accepting an allow-listed requested survey; they are equivalent to a version-2 document with `explicit_request: ALLOW_LISTED` and no rules. **New version-2 rule sets start with `explicit_request: DISABLED`.** Turning it on is a deliberate configuration change that raises a warning (ASN-013) which the maker acknowledges and the checker sees, so it is enabled only through an approved version.

**Evaluation order (deterministic):**
0. **Rule set.** Evaluation uses the ACTIVE rule set of the **case's program version** (for a new request, the ACTIVE program version; for an existing case, its pinned program version, whatever has been published since). If that program version has no ACTIVE rule set: PENDING_ASSIGNMENT, reason `NO_ACTIVE_RULE_SET`.
1. **Explicit request.** If the intake request names a `survey_code`: when `explicit_request` is `ALLOW_LISTED` and the code is in `allowed_survey_codes`, select it (basis `REQUESTED_SURVEY`); otherwise (not listed, or `DISABLED`) reject the request with 422 `survey_not_permitted` exactly as CP-02 does. A requested code is never silently replaced (FR-ASN-002).
2. **Rules.** Enabled rules are evaluated in ascending `priority` (lower number first). Priorities are unique within a rule set, so the order is total.
   - TRUE → the rule **matches**; select its survey (basis `RULE_MATCH`) and stop.
   - FALSE → continue.
   - UNKNOWN → if the rule's `on_unknown` is `BLOCK` (default), stop with PENDING_ASSIGNMENT, reason `RULE_INPUT_UNKNOWN`: the platform cannot show that a higher-priority rule does not apply, so it does not guess. If `SKIP`, continue as for FALSE.
3. **Default.** `ASSIGN` → select the default survey (basis `DEFAULT_SURVEY`). `PENDING` → PENDING_ASSIGNMENT, reason `NO_RULE_MATCHED` (rule sets with no rules keep the CP-02 reason `NO_DEFAULT_SURVEY`).
4. **Target check.** The selected `survey_code` must have an ACTIVE, executable version. If not (none published, or withdrawn): PENDING_ASSIGNMENT, reason `NO_ACTIVE_SURVEY_VERSION` (CP-02 behaviour). If the ACTIVE version is on hold (§12): reason `SURVEY_VERSION_ON_HOLD`. For an existing case the selected survey's input contract must also be satisfied by the case's pinned program version; if not: reason `SURVEY_INCOMPATIBLE_WITH_CASE_PROGRAM`. An existing case is never evaluated against a newer input schema.
5. **Failure.** An unexpected evaluator error never loses a request: the case is created PENDING_ASSIGNMENT with reason `EVALUATION_ERROR` and the error is logged with the correlation id (no values).

The result pins program version, survey version, rule-set version and `configuration_hash` in `case_assignments` as in CP-02.

### 6.4 Conflict handling
- **At run time there are no conflicts:** unique priorities and first-match give exactly one result.
- **At authoring time** the validator reports: duplicate priorities (error); a rule whose condition is identical to a higher-priority rule's, or that follows an enabled `always` rule (error: unreachable); rule pairs that can both be true for some input and select different surveys (information: "overlap resolved by priority", listed for the checker); a default of `PENDING` (warning: cases can wait for manual assignment); a target not in `allowed_survey_codes` (error).
- Overlap detection is exact for conditions made of enum, boolean and integer-range comparisons on `input:` facts, and conservative ("may overlap") otherwise. It never blocks; it informs.

### 6.5 Traceability and explainability
Every evaluation (intake, manual re-evaluation, simulation) produces a **decision trace**:
- rule-set version and hash; program version; evaluation time;
- derived facts as codes;
- for each rule in priority order: result (MATCHED, NOT_MATCHED, UNKNOWN_BLOCKED, UNKNOWN_SKIPPED, DISABLED, NOT_EVALUATED after the match), and for each leaf its fact pointer, operator and TRUE/FALSE/UNKNOWN;
- the outcome: selected survey code and version with basis, or the pending reason.

**Stored traces (real cases)** are written to `assignment_decisions` (append-only) and **never contain an input value**. They have two parts:
- **Summary** (INTERNAL, shown with `case.read`): outcome, basis or pending reason, selected survey code and version, and per rule its result and, for an unknown rule, the *names* of the fields that had no value. This is what the case screen's **Why this survey** panel shows by default.
- **Detail** (protected, returned only to callers with `case.read_context`, audited as `case.assignment_detail_viewed`): per condition its field, operator, configured comparison value and TRUE/FALSE/UNKNOWN, and calculated-field values. A condition result on a CONFIDENTIAL field lets a reader infer something about the value ("product type is ILP: true"), so the detail takes the protection of the fields it concerns even though it stores no value.

Residual inference, accepted and documented: the selected survey code and the name of the matching rule are INTERNAL operational data (as the survey code already is in CP-02) and may themselves suggest case attributes. Rule and survey names must therefore not contain customer data, which configuration never does.

Traces, audit details, case events and application logs carry ids, codes and field names only. A test scans them for the submitted synthetic values.

**Simulator traces** are different: the input is a synthetic profile typed by the user, so the response shows the actual values beside each condition and evaluates every rule (no stop after the match), presenting a lower-priority rule that is also true as "also matches, not used". Simulator responses are never stored.

### 6.6 Simulator
`assignment.simulate` users choose a program version and a rule set in **any** state (including a draft), enter a synthetic profile in the schema-generated form (or load a saved scenario), and get the trace. Nothing is persisted and no case is created. The request body is never logged. The screen states that only synthetic data may be entered.

**Test scenarios** are saved with the rule-set draft: a name, a synthetic `variables` document and the expected result (survey code or pending reason). They run on every validation; all must pass before freeze, and at least one is required per rule and for the default (warning if missing, error if any fails). They are the rule set's release evidence (§2.5).

### 6.7 Reassignment and resume (OD-011; approved with amendments)
| # | Rule |
|---|---|
| RS-1 | Publishing any configuration never changes an existing case. READY cases keep their pinned survey version even after it is SUPERSEDED. |
| RS-2 | **Assign (C3):** a supervisor (`case.reassign`, within scope) resolves a PENDING_ASSIGNMENT case either by **re-evaluating** it against the ACTIVE rule set of the case's **pinned program version**, or by **choosing** a survey from that rule set's allow-list whose input contract the pinned program version satisfies. Structured reason code required. A re-evaluation that still selects no survey is a successful command: **HTTP 200**, a new decision row with the pending reason, the case still PENDING_ASSIGNMENT, no assignment row. |
| RS-3 | **Reassign (C4):** allowed only while the case is READY and **no attempt has ever been created**. Same two modes as RS-2. The old `case_assignments` row is superseded, never altered; a new row and a new decision trace are written; audited with old and new version ids. A re-evaluation of a READY case that selects no survey keeps the existing assignment (HTTP 200, decision recorded, nothing superseded). |
| RS-4 | After any attempt exists, reassignment is not possible. The route is cancel and resubmit with a new reference, as decided for snapshot correction (D-06). |
| RS-5 | PENDING_ASSIGNMENT cases are **not** re-evaluated automatically when rules or surveys are published. A supervisor runs "Re-evaluate pending cases" for a program (explicit, audited, each case individually traced). |
| RS-6 | Resume across attempts: each attempt starts a new survey run from the beginning under the case's pinned assignment (the existing OD-011 default). Carrying answers from an earlier attempt is a CP-04/CP-05 design question and is not built or configured in CP-03. |
| RS-7 | Re-evaluation uses the case's stored context snapshot, decrypted in the server for evaluation only, validated as it was at intake against the pinned program version's schema. It is not a context disclosure and returns no values. A case is never evaluated against a schema other than its pinned one. |
| RS-8 | A published survey version found to be wrong is put on hold or withdrawn (§12). Cases pinned to it cannot start a call until remediated. |

RS-1..RS-8 were approved by the owner on 1 Jan 2027 with the amendments now reflected above.

## 7. Conversation behaviour configuration (authoring only)

### 7.1 Conversation profile (`conversation-profile.v1`)
| Section | Content | BEH |
|---|---|---|
| Persona | Display name, role description, organisation and unit names as spoken, tone and style guidance | 001 |
| Platform rules (read-only) | Shown in the editor, not editable: never claim to be human; never ask for passwords, OTPs or secret codes; never mention tools, flags, scoring or internal systems; one question at a time; record before speaking; never reveal expected answers | 001, 004, 005, 011, 012 |
| System instructions | Ordered free-text instructions for the whole conversation (length-limited) | — |
| Greeting and introduction | Greeting wording, purpose statement, availability check, with substitution | 002 |
| Disclosures | AI disclosure wording and recording disclosure wording per language. The disclosure step is mandatory and cannot be disabled. | 002 |
| Language | Default language, supported languages, behaviour when the customer uses an unsupported language (fixed: approved message then handoff) | 003 |
| Response handling | Acknowledgement style, default clarification limit, low-confidence confirmation, unclear-response wording, filler handling ("take your time") | 006, 009, 013 |
| Starter content | Optional default verification module inserted into new surveys that use this profile | — |
| Inactivity | Ordered steps: after *n* seconds of silence → prompt with wording; …; final step → closing wording and end (`UNRESPONSIVE`). Seconds strictly increasing; 2–5 steps; last step must end. | 025 |
| Limits | Maximum conversation duration (default 900 s) and its closing wording | 024 |
| Handlers | Wrong number; callback request (wording, what to capture: preferred day/time as text); refusal; opt-out from future calls; human handoff (triggers, wording, approved contact statement) | engine §6 |
| Conclusion | Closing wording, with a variant when concerns were noted (no promises of outcomes) | 010 |

Voice runtime items (barge-in, turn detection, echo gate, warm line: BEH-020..023, 026) are not authoring content in CP-03.

### 7.2 Survey-level conversation content
Opening, identity and conclusion **modules** carry the questions of those stages (for example the identity questions and their gate). The profile carries wording that is the same across surveys. A survey can override profile wording only for greeting, purpose statement and conclusion, and the override is part of the survey's approval.

### 7.3 Languages and translations
Every spoken text field is a map of language → text. The profile's `supported_languages` lists the languages the survey must cover; validation reports any missing translation as an error for supported languages. Until OD-005 is decided, the platform allow-list contains `en` only, so every survey is English-only and unsupported languages route to handoff (the existing interim rule). Adding a language is configuration once the owner approves the set.

### 7.4 Structured answers and evaluation instructions
- Each question defines a typed answer (§5.1). The engine will store response revisions against `question key` + survey version (CP-04). CP-03 fixes the keys, types and option values so that downstream schemas are stable.
- The survey's `evaluation` section holds: general evaluation instructions; **outcome definitions**, i.e. authored guidance text for each platform outcome (`PASS`, `REVIEW`, `ESCALATE`, `UNVERIFIABLE`); and the `indicator_tags` vocabulary used by rubrics (for example a mis-selling indicator). The outcome values themselves and the derivation rule table are platform-defined and owned by OD-015 at CP-06. Authors cannot add outcome values.
- Candidate flags and rubric text are inputs to post-call evaluation (ADR-009). Nothing authored in CP-03 makes a model's in-call judgement authoritative.

### 7.5 Compliance content is unapproved
All wording created in CP-03 is synthetic fixture content. AI-disclosure wording, identity checks, the language set, persona name and brand, and remedial explanations are owner and compliance decisions (OD-002, OD-005, CP00-004, CP00-033, CP00-046). The platform marks every program, module, profile and survey as `test_only`. **The flag is read-only in CP-03: no user, role or API call can set it to false** (PRG-012; the contract has no writable `test_only`). A `test_only` survey can be selected only by `test_only` program versions (the CP-02 synthetic-traffic rule). Approvals given in CP-03 are approvals of synthetic configuration on static evidence and imply no production or compliance approval.

## 8. Validation rules

Severity: **E** blocks freeze; **W** must be acknowledged by the maker and is shown to the checker; **I** is information. Validation runs on demand, on every save (result cached against `row_version`) and authoritatively inside the freeze transaction. Findings carry a code, a JSON pointer into the document, and message parameters; they never echo customer data (there is none in configuration).

### 8.1 Program (PRG)
| Code | Sev | Rule |
|---|---|---|
| PRG-001 | E | Input schema conforms to the program-input meta-schema (closed subset: depth ≤ 3, arrays with `maxItems`, bounded strings, no `number`, no `$ref`) |
| PRG-002 | E | Every leaf has a `title` and an `x-classification` |
| PRG-003 | E | No `SENSITIVE_PII` leaf while OD-002 is undecided (CP-02 rule 3, carried) |
| PRG-004 | E | Constraints are coherent: `minLength ≤ maxLength`, `minimum ≤ maximum`, `minItems ≤ maxItems`, enum values unique and non-empty, `pattern` compiles within the safe-regex limits, every `required` name exists; sharing limits and the field order (§4.6) name only fields and groups that exist |
| PRG-005 | E | `x-value-type: decimal` only on string leaves whose pattern admits only decimal numerals |
| PRG-006 | E | Derived facts: unique names, conditions type-check, values within the declared enum, default present, no reference to `derived:` facts |
| PRG-007 | W | Compatibility with the ACTIVE version: removed fields, type changes, narrowed enums, optional → required are listed as **breaking for sources** |
| PRG-008 | W | A field's classification was lowered compared with the ACTIVE version |
| PRG-009 | E | A rule set for this program version exists and validates (bundle, §2.4), checked at freeze |
| PRG-010 | I | Surveys whose input contract the new schema no longer satisfies |
| PRG-011 | E | A derived fact's classification is lower than the highest classification of the inputs it reads, or is missing |
| PRG-012 | E | `test_only` is false (not permitted in CP-03; the flag is read-only) |

### 8.2 Module, profile and survey (SUR)
| Code | Sev | Rule |
|---|---|---|
| SUR-001 | E | Document conforms to its JSON Schema |
| SUR-002 | E | Keys unique (steps in a module; section aliases in a survey); keys match the key pattern |
| SUR-003 | E | Every module and profile reference resolves to a version that may be pinned (§3.3) |
| SUR-004 | W | A pinned module or profile version is SUPERSEDED (newer version available) |
| SUR-005 | E | Placement: at most one OPENING, first; at most one IDENTITY, before STANDARD; at most one CONCLUSION, last |
| SUR-006 | E | Every fact in any condition or token has a producer (§4.1) |
| SUR-007 | E | Operators and comparison values are valid for the fact type (§6.1) |
| SUR-008 | E | An `answer:`, `answer_status:` or `gate:` fact is used only at a point that is always after its producer |
| SUR-009 | E | Route targets exist and are forward (§5.3); no route on a STATEMENT |
| SUR-010 | E | Choice questions have 2–20 options with unique values; `min_selected ≤ max_selected ≤` option count |
| SUR-011 | E | Every step is reachable from the start on at least one path |
| SUR-012 | E | A **mandatory** question is reachable on every path on which its module and its own applicability hold, i.e. no route can skip a mandatory applicable question (skipping is expressed with `applicable_if`, not with routes) |
| SUR-013 | E | Every path ends in CONCLUSION or a terminal outcome |
| SUR-014 | E | Routes on one question: no two routes with identical conditions; no route after an `always` route |
| SUR-015 | E | Exposure: no `BACKEND_ONLY` token in spoken text; no `POST_VERIFICATION` token reachable before `gate:identity` |
| SUR-016 | W | A PII or CONFIDENTIAL variable is set to `IMMEDIATE` where the program permits it |
| SUR-028 | E | A variable's exposure in the survey is more open than the program's limit for that field |
| SUR-029 | E | The program requires customer verification and the survey has no IDENTITY section, or its profile says verification is not required |
| SUR-030 | E | Greeting, purpose, disclosure or any other wording that can be spoken before the identity gate (profile text and survey overrides included) contains a `POST_VERIFICATION` or `BACKEND_ONLY` token |
| SUR-017 | E | `expected` refers to an `input:` fact of a comparable type, and that fact is `BACKEND_ONLY` |
| SUR-018 | E | IDENTITY module has a gate whose `pass_when` uses only its own answers; `max_attempts` 1–3 |
| SUR-019 | W | No IDENTITY section (allowed only when the **program** does not require verification and the profile says `NOT_REQUIRED`) |
| SUR-020 | E | Every supported language has text for every spoken field; no text for unsupported languages |
| SUR-021 | E | Inactivity steps strictly increasing, 2–5 steps, last step ends; maximum duration within platform bounds |
| SUR-022 | E | Mandatory disclosure wording present in the profile for each supported language |
| SUR-023 | W | A condition can evaluate UNKNOWN because it reads an optional input without an `is_present` guard |
| SUR-024 | W | A question has no rubric, or a mandatory question has `on_decline: CONTINUE` |
| SUR-025 | E | Text length limits; no control characters; tokens well-formed and formatter valid for the fact type |
| SUR-026 | E | A `test_only` dependency in a survey that is not `test_only` |
| SUR-027 | I | Path summary: number of distinct paths, longest and shortest path, mandatory questions per path |

### 8.3 Assignment rules (ASN)
| Code | Sev | Rule |
|---|---|---|
| ASN-001 | E | Document conforms to `assignment-rule-document.v2` |
| ASN-002 | E | Priorities unique; rule ids unique |
| ASN-003 | E | Conditions use only `input:`, `derived:` and `case:` facts of the program version, with valid operators and values |
| ASN-004 | E | Every target and the default are in `allowed_survey_codes` |
| ASN-005 | E | A selectable survey that **has** a live executable version is incompatible with the program version: its input contract is not satisfied (missing field, incompatible type, enum value relied on but absent, a needed value that is optional). Reconciled with `ASN-015` and refinement F-12 (owner direction, close of Milestone 1): a survey that is deliberately listed but not yet executable is **not** an error |
| ASN-006 | E | Unreachable rule (identical to, or after an `always`, higher-priority rule) |
| ASN-007 | I | Overlapping rules with different targets, resolved by priority |
| ASN-008 | W | Default is `PENDING`; or a rule has `on_unknown: SKIP` |
| ASN-009 | W | A condition can evaluate UNKNOWN (optional input without guard) with `on_unknown: BLOCK` |
| ASN-010 | E | A saved test scenario fails (its author's expected result is not what the rules give, §16); a scenario's variables do not validate against the program schema |
| ASN-011 | — | Withdrawn: replaced by ASN-014 |
| ASN-012 | E | A non-`test_only` program version can select a `test_only` survey |
| ASN-013 | W | `explicit_request` is `ALLOW_LISTED` (external sources may name a survey) |
| ASN-015 | W | A selectable survey has no live executable version (not authored yet, no version published, a placeholder, or withdrawn); cases selecting it wait for assignment (`NO_ACTIVE_SURVEY_VERSION`) and are never reassigned automatically when it is published (RS-5) |
| ASN-014 | E | Required scenario coverage missing: the saved scenarios must include at least one that matches each enabled rule, one that takes the default, one with a missing optional input used by a rule, one for each pair of overlapping rules reported by ASN-007, and, when explicit requests are allowed, one with a survey outside the allow-list (expected: request rejected) |

**What is and is not accepted for a selectable survey (reconciliation).** A rule set or program may list a survey that is not executable yet: that is a deliberate configuration, reported as `ASN-015`, acknowledged by the maker, visible to the checker, and its cases stay pending. Nothing else is treated as valid silently: a malformed code or document is `ASN-001`; a target outside the permitted list is `ASN-004`; a live survey that does not fit the program version is `ASN-005`; a `test_only` survey under a program that is not is `ASN-012`; and a survey of another market or organisation is invisible to the rule set and therefore counts as not live. The same checks run again at every publish (§2.4). Publishing never reassigns a pending case.

### 8.4 Lifecycle (LIF), returned as problems rather than lint findings
All are HTTP 409 with `application/problem+json`: `VERSION_CONFLICT` (stale `row_version`), `DRAFT_EXISTS`, `CANDIDATE_EXISTS` (another version already submitted or approved), `INVALID_STATE_TRANSITION`, `VALIDATION_BLOCKED` (errors present at submit; the report is in the problem body), `WARNINGS_NOT_ACKNOWLEDGED`, `EVIDENCE_MISSING`, `SOD_CONFLICT` (approver is an author), `CONTENT_HASH_MISMATCH`, `PUBLISH_BLOCKED`, `IN_USE` (retire refused), `HOLD_EXISTS`, `NO_ACTIVE_HOLD`. A manual re-evaluation that still selects no survey is not an error: it returns success with the recorded decision and the case stays pending.

## 9. Backend modules, audit and events

| Module | Responsibility |
|---|---|
| `modules/configuration` (extended) | Lifecycle service for all artefact types (states, authorship, reviews, evidence, hashes); program authoring; diff service |
| `modules/conditions` (new) | `condition.v1` parser, type checker, three-valued evaluator, trace builder, overlap analysis. Pure functions, no I/O. Used by programs (derived facts), surveys and assignment. |
| `modules/surveys` (new) | Modules, profiles and surveys: documents, reference resolution, input-contract derivation, graph compiler, linter, preview walker |
| `modules/assignment` (new; takes over `resolve_assignment` from `configuration`) | Rule-set documents, evaluation, decisions, simulator, test scenarios, case assign and reassign commands (through the `cases` service) |

Content hashes: SHA-256 over the RFC 8785 canonical form of the version's content documents (configuration is not protected data, so an unkeyed hash is appropriate; data-classification rule 7 concerns protected values only).

Audit actions (one per command, same transaction, via `modules/audit/writer.py`): `config.version.created`, `.saved` (every draft save is audited with the new `row_version` and hash; saves are not coalesced), `.submitted` (covers the freeze), `.approved`, `.rejected`, `.submission_cancelled`, `.published`, `.superseded`, `.retired`, `.discarded`, `.hold_placed`, `.hold_released`, `.withdrawn`; `case.assigned`, `case.reassigned`, `case.assignment_reevaluated` (re-evaluation that left the case pending), `case.assignment_detail_viewed`. Names follow the CP-02 audit style (`case.cancelled`). Details carry artefact type, codes, version ids and hashes only. Simulations and previews are not audited (no data, no state change); denials are audited as in CP-01.

Case events follow the CP-02 event schema naming: `CASE_ASSIGNED` (existing; now also emitted for C3 and C4 with the new basis values and a `supersedes_assignment_id` when it replaces an assignment) and `CASE_ASSIGNMENT_REQUIRED` (existing; also emitted when a re-evaluation leaves the case pending with a different reason). No new case event type is introduced. Payloads are defined in `cp03-case-events.schema.json`, a compatible extension of the CP-02 schema. Through the CP-02 case-event and outbox writers; no relay is deployed (ADR-011).

## 10. How later checkpoints consume this configuration
CP-03 stores configuration; it executes none of it. The table shows where each part is used later. Nothing in CP-03 calls a model, places a call or evaluates a conversation.

| Configured in CP-03 | Consumed by | Checkpoint |
|---|---|---|
| Survey sections, questions, conditions, routes (compiled graph) | Conversation engine: decides the current question, applicability, next step and completion. The model never decides these. | CP-04 |
| Profile persona, system instructions, tone, response guidelines; question wording, wording mode, agent instructions, examples | Prompt compiler: builds the scoped instructions for the current state only | CP-04 |
| Customer-field exposure levels, expected answers | Engine and prompt compiler: what may be given to the model and when; server-side comparison | CP-04 |
| Gates (disclosure, identity, completion) | Engine: backend-controlled; cannot be bypassed | CP-04 |
| Greeting, disclosures, conclusion, handler wording (wrong number, callback, refusal, opt-out, handoff, unclear response) | Engine and prompt compiler; sets the **conversation disposition** | CP-04 |
| Inactivity steps and timing, maximum duration | Voice runtime timers | CP-05 |
| Answer definitions (keys, types, options), evidence requirement | Response revisions and evidence links | CP-04, CP-05 |
| Rubrics, candidate indicators, indicator tags, evaluation instructions, outcome guidance | Post-call evaluation, which produces the **business outcome** under the platform rule table (OD-015) | CP-06 |
| Frozen versions and release evidence | Test Lab regression against frozen snapshots | CP-07 |
| Hold and withdrawal status of the pinned survey version | Mandatory start-of-call check (§12) | CP-05, CP-08 |

Three result concepts stay separate (state-machines.md §2–5): the **technical disposition** of an attempt (telephony or transport), the **conversation disposition** (what happened in the conversation; set by handlers and the engine) and the **business outcome** (PASS, REVIEW, ESCALATE, UNVERIFIABLE; set only by post-call evaluation). Authors configure wording and guidance for all three areas but cannot add, rename or merge their values.
- The engine loads `survey_versions.definition_document` (resolved, with graph) by the case's pinned version. Nothing else is needed to know what to ask.
- The prompt compiler consumes profile content, step wording and guidance, and the exposure levels.
- Evaluation (CP-06) consumes rubrics, candidate flags, indicator tags and outcome definitions.
- Test Lab (CP-07) runs against STAGING snapshots and appends runtime evidence to the review record.

Anything the engine needs that this model does not yet carry is added as a schema revision (`survey-definition.v3`), never by changing published documents.

## 11. Business-user experience (owner direction, mandatory)

### 11.1 Rules
1. **Simple by default.** Creating a question needs: wording, answer type (default Yes/No), answer options where the type has them, mandatory or optional (default mandatory), and optionally "when to ask" (default always). Everything else has a working default.
2. **Powerful when needed.** All advanced settings sit under **one collapsed "More options" section** in the question editor (owner refinement, final approval); inside it each group opens on request: what happens next (answer-specific routes), nested conditions, clarification limit, answer recognition (option aliases), response handling (decline, low-confidence confirmation, remedial explanation), expected-answer comparison, agent instructions, conversation examples, evaluation rubric, candidate indicators, answer name. A collapsed group shows a one-line summary when it has content.
3. **Defaults that remove work.** What happens next: the next question that applies. Wording mode: natural. Clarification: the profile's default. New survey: the conversation style is preselected when the market has exactly one live style or when the survey is started from an existing survey (otherwise it is one choice from a list), and when that style requires verification its default verification module is inserted. Codes and keys are generated.
4. **One workspace.** Survey Studio holds everything a survey author does: sections and questions, inserting library modules at any position, conversation wording, customer-field use, evaluation guidance, preview, history and Submit for approval. Tabs and side panels, not separate management screens. No wizard.
5. **Three author actions:** Save draft, Preview, Submit for approval.
6. **Business language.** See §11.2. Conditions are shown and edited as sentences ("Ask when Product type is ILP or PAR"). Customer fields are picked by label from a list grouped as the program defines them.
7. **Nothing technical is required.** No JSON, expressions, pointers, state definitions, hashes or permission codes are shown in author workflows. Content fingerprints, internal state names and identifiers appear only under "Technical details" on governance screens, collapsed.
8. **Validation speaks plainly and links to the place.** Each finding has a plain-language message and opens the section, question or field concerned. Codes (SUR-012) are shown as a small secondary reference for support.
9. **Versions look different.** Draft, live, replaced and withdrawn versions have distinct status pills and a read-only banner on anything that is not a draft.
10. **The routing picture is generated and read-only,** always drawn from the same compiled graph the server validates.

### 11.2 Terminology (interface → specification)
| In the interface | In specifications and backend |
|---|---|
| Customer fields | Input variables; `input:` facts; program input schema |
| Calculated fields | Derived facts |
| When to ask | Applicability condition (`applicable_if`) |
| What happens next | Routes; default next |
| Section | Section (module reference or inline module) |
| Library module | Question module version |
| Conversation style | Conversation profile |
| Shared with the assistant: from the start / after verification / never | Exposure `IMMEDIATE` / `POST_VERIFICATION` / `BACKEND_ONLY` |
| Answer on file (checked privately) | `expected` comparison |
| Things to listen for | Rubric (satisfactory / concern / red flag) |
| Indicators | Indicator tags; candidate flags |
| Routing picture | Compiled graph |
| Why this survey | Assignment decision trace |
| If the information is missing: wait for review / skip this rule | `on_unknown` BLOCK / SKIP |
| Draft, Waiting for approval, Approved – not yet live, Live, Replaced, Returned, Withdrawn, Archived | Version states (§2.1) |
| Program setup | Program configuration (input schema, classification, derived facts) |
| Survey selection | Assignment rules |
| Test only | `test_only` (read-only in CP-03) |
| Waiting for survey assignment / Ready for callback / Scheduled / Call in progress / Waiting for evaluation / Waiting for review / In review / Closed / Cancelled | Case statuses `PENDING_ASSIGNMENT` / `READY` / `SCHEDULED` / `IN_PROGRESS` / `PENDING_EVALUATION` / `PENDING_REVIEW` / `IN_REVIEW` / `CLOSED` / `CANCELLED`. **Operations screens show these labels too** (owner refinement). API, event and database values are unchanged; the mapping lives in the frontend only. Pending reasons and assignment bases get plain-language labels the same way. |

### 11.5 People on business screens (owner correction, Milestone 1)
The API, the database and the audit trail identify people by a stable opaque reference (`principal:<uuid>`), never by name. Business-facing screens show:
- **You** for the signed-in user;
- the colleague's **display name** when the sign-in service has supplied one (the `name` claim each user already presents when signing in; the portal remembers it in memory for the people it has seen sign in, stores nothing and looks nothing up elsewhere);
- otherwise a neutral fallback ("Colleague ab12") and "System setup" for seed and fixture actions.

The stable reference stays in the audit trail and under "Technical details". No identity directory, user-management function or external lookup exists or is added. A durable name (one that survives a restart of the portal) would need either a stored display name or a directory lookup, which is an owner decision.

### 11.3 Who works where
The permission model and roles are unchanged. Navigation is grouped by responsibility, and each entry is shown only to users who hold its permission.

| Responsibility | Role (existing) | Works in |
|---|---|---|
| Survey authoring | SURVEY_MAKER | **Survey Studio**; **Module library** when maintaining reusable modules |
| Review and publishing | SURVEY_CHECKER | **Approvals** (inbox, review, publish; hold and withdraw) |
| Survey selection rules | SURVEY_MAKER (`assignment.edit`), checked by SURVEY_CHECKER | **Survey selection** (rules, test scenarios, simulator) |
| Program and integration configuration | Holders of `program.edit` (program setup); PLATFORM_ADMIN (sources) | **Program setup** (customer fields, data protection labels, calculated fields), kept apart from everyday authoring |
| Operations | OPERATIONS_OFFICER | Callback cases; simulator; reads surveys |
| Case assignment | SUPERVISOR | Case page: Why this survey, assign, reassign; pending re-evaluation |

Survey authors meet program configuration only as the list of customer fields they can pick from.

### 11.4 Measurable simplicity requirements
These are acceptance criteria (F004 FR-UX-001..004), not style preferences:
- A mandatory Yes/No question is created by typing its wording and confirming, because type and mandatory are defaulted.
- A five-question survey is created from an empty Survey Studio and submitted for approval **without opening any advanced group**, using only the default fields.
- Inserting a library module takes a position choice and a module choice.
- On first display of the question editor every advanced group is collapsed.
- Author-facing screens contain none of the denied technical terms (a maintained list: JSON, pointer, schema, hash, state machine, fact, expression, internal state codes, permission codes), verified automatically on the rendered text of Survey Studio, Module library, Survey selection and the case panel. Program setup and the governance "Technical details" expanders are the documented exceptions.
- Every validation finding rendered in the interface has a link that moves focus to the affected control.
- The nine owner journeys (plan §5) are automated end to end with a recorded count of required actions. **The targets are the action counts of the approved mockups** (`06-ui-ux/mockups/cp-03/journeys.md`). An implemented journey that needs more actions than its target is reported to the owner with the reason and is not silently adopted as the new baseline; once a journey meets its target, any later increase fails the test.
- At 390 px, screens that are read-only present read-only content (text and disabled controls), not editable-looking controls.

## 12. Holding or withdrawing an incorrect published survey

Published content is never edited or deleted. Two controls stop it from being used.

| Control | Effect on the version | Reversible | Who |
|---|---|---|---|
| **Hold** | A hold record is attached (`configuration_version_holds`); the version's state and content are unchanged | Yes: release the hold | `survey.activate` (checker), reason code and comment |
| **Withdraw** | State becomes WITHDRAWN (L11); content unchanged | No: publish a corrected new version | `survey.activate`, reason code and comment |

Rules:
1. **No new assignments.** Assignment never selects a version that is on hold or withdrawn. While the live version of a survey is on hold, cases that would select it are created PENDING_ASSIGNMENT with `SURVEY_VERSION_ON_HOLD`. After withdrawal the survey has no live version (`NO_ACTIVE_SURVEY_VERSION`) until a new version is published; the previous version is not revived automatically. Manual selection refuses such versions too.
2. **Affected cases are identifiable.** A query lists non-terminal cases whose current assignment pins the version, split into "no call attempt yet" and "attempt exists". Those cases show a warning banner. Nothing on the case is changed by the hold itself.
3. **No future call execution.** Starting any attempt (state-machines C9 and C10) must check that the case's pinned survey version is neither on hold nor withdrawn, and refuse otherwise (`SURVEY_VERSION_UNAVAILABLE`). CP-03 builds the status and the check function; **wiring the check into call start is a mandatory prerequisite for any real call execution** and is recorded as a gate in CP-05 (browser attempts) and CP-08 (telephony). An attempt already in progress is not interrupted by CP-03 controls; stopping live calls is a CP-05/CP-08 decision.
4. **Remediation is explicit and authorised.** A supervisor reassigns affected cases that have no attempt (RS-3, reason `SURVEY_VERSION_WITHDRAWN`), individually; cases with an attempt follow cancel and resubmit (RS-4) or wait for the hold to be released. Nothing is reassigned automatically.
5. **Audit history.** Placing and releasing a hold and withdrawing write lifecycle events and audit events with actor, reason code, comment and version ids. Reassignments are audited per case as usual. The version history shows the hold periods.
6. **Scope.** Holds and withdrawal apply to survey versions. A defective module or profile is handled by holding or withdrawing the surveys that pin it (found through "where used"), and retiring the module version so it cannot be pinned again.
7. Historical evidence is unaffected: completed cases keep their pinned version and it remains readable and reproducible.

## 13. Controlled codes (complete for CP-03)
| Set | Values |
|---|---|
| Assignment basis | `DEFAULT_SURVEY`, `REQUESTED_SURVEY` (CP-02); `RULE_MATCH`, `MANUAL_SELECTION` |
| Decision trigger | `INTAKE`, `REEVALUATION`, `MANUAL_SELECTION`; `SIMULATION` (API responses only, never stored) |
| Pending reason (`assignment_reason`) | `NO_DEFAULT_SURVEY`, `NO_ACTIVE_SURVEY_VERSION` (CP-02); `NO_RULE_MATCHED`, `RULE_INPUT_UNKNOWN`, `NO_ACTIVE_RULE_SET`, `SURVEY_VERSION_ON_HOLD`, `SURVEY_INCOMPATIBLE_WITH_CASE_PROGRAM`, `EVALUATION_ERROR` |
| Assignment change reason (supervisor) | `RULES_PUBLISHED`, `SURVEY_PUBLISHED`, `INCORRECT_ASSIGNMENT`, `SURVEY_VERSION_WITHDRAWN`, `OPERATIONAL_DECISION`, `SYNTHETIC_TEST_SETUP` |
| Retire reason | `REPLACED`, `NO_LONGER_USED`, `SYNTHETIC_TEST_CLEANUP` |
| Hold and withdrawal reason | `INCORRECT_CONTENT`, `DEFECT_FOUND`, `COMPLIANCE_WITHDRAWAL`, `SYNTHETIC_TEST` |
| Rule result (trace) | `MATCHED`, `NOT_MATCHED`, `UNKNOWN_BLOCKED`, `UNKNOWN_SKIPPED`, `DISABLED`, `NOT_EVALUATED` |
| Condition result | `TRUE`, `FALSE`, `UNKNOWN` |
| Rejected-request error (422) | `survey_not_permitted` (CP-02) |
| Call-start refusal (from CP-05) | `SURVEY_VERSION_UNAVAILABLE` |

No set has an "other" value and none accepts free text on a case. Comments exist only on configuration governance actions (reviews, holds, withdrawals), which contain no customer data.

## 12. Milestone 2 implementation notes (1 Jan 2027)
- **One lifecycle, a hook per type.** `modules/configuration/lifecycle.py` holds the lifecycle, approval, evidence and audit code; each artefact type registers its checks, freezing, publish and retire blockers and comparison form. `modules/surveys` registers modules, conversation profiles and surveys. Nothing is duplicated.
- **One condition engine** (`modules/conditions`) serves questions, sections, routes, verification rules and calculated fields.
- **Indicators follow the module.** Inserting a library module adds the indicators its questions use to the survey's evaluation list, so the author never has to look them up.
- **Verification fits the program.** A new survey starts with the style's verification module when the chosen program has the customer fields it needs; otherwise with the first library verification module that fits. A survey author still cannot remove required verification (SUR-029).
- **SUR-024** ("no things to listen for") is reported once per survey as information. **SUR-012** is strict: a route may not skip a mandatory question unless that question's "When to ask" excludes the case.
- **Calculated fields** are validated and can be evaluated; storing their values at intake arrives with `assignment_decisions` in Milestone 3.
- **BFF call volume.** A Studio page makes about eleven API calls. Content of versions that are no longer drafts is cached per signed-in session for 60 seconds in the BFF; the state of a version is never cached. The per-subject rate limit and interactive authoring are an open owner decision (M2-evidence §9).

## 14. One case, one survey; many modules (owner clarification, 1 Jan 2027)

**One callback case has one assigned survey version at any time.** A survey is the complete configuration of one customer conversation. A reusable question module is a building block inside it. Two engines with separate responsibilities follow from this:

| Engine | Question it answers | When | Inputs |
|---|---|---|---|
| **Survey selection** (`modules/assignment`) | Which complete, published survey version does this case receive? | At intake, and when a supervisor re-checks or chooses | Customer fields, calculated fields, case facts |
| **Conversation applicability** (`modules/surveys`: compiled graph, preview walker; the conversation engine in CP-04) | Which sections, modules and questions of that survey apply, and what comes next? | During the conversation | The same facts, plus the customer's answers and the gates |

Rules that follow, all enforced by what is already built:

1. **Several modules may apply to the same customer at once.** Each section carries its own "when to include" condition; they are evaluated independently, in the authored order. After an applicable module the conversation continues with the next applicable one unless an explicit forward route or a platform ending applies.
2. **One opening, one verification stage, one closing.** Greeting, introduction, AI and recording disclosure, consent, availability, inactivity, unclear-answer handling, callback, refusal, opt-out, handover, the closing message and the ending belong to the survey and its pinned conversation style, never to a business module. A survey has at most one IDENTITY section (`SUR-010`), an IDENTITY module contributes its questions to that one stage (configured retries stay inside it), and OPENING and CONCLUSION sections are single and placed first and last. Adding a module therefore cannot add a second greeting, disclosure sequence, verification or goodbye.
3. **A module's routing cannot silently skip another module's mandatory question.** Routes go forwards only; a route that would pass an applicable mandatory question is an error (`SUR-012`), also across module boundaries; references between modules must resolve (`SUR-005`, `SUR-006`, `SUR-011`); conditions may use only answers that can exist at that point (`SUR-023`); nothing may be shared before the verification and information-sharing gates allow it (`SUR-028`..`SUR-030`).
4. **Ending early is not completing.** A refusal, a failed verification, a wrong number, a callback request, an opt-out or a handover ends the conversation through the standard handler. The customer is never pressed to continue, and the run is not a completed survey: only a walk that reaches the closing is. The preview shows each of these endings (`customer_event`, `identity_gate`) and lists the applicable mandatory questions left unasked.
5. **Frozen and repeatable.** A published survey carries the exact module and style versions it pinned, resolved into its own document. A newer module version changes neither a published survey nor a case assigned to it. Nothing is assembled from live modules at call time: every module that can be included, and its condition, is part of the approved survey.
6. **Explaining it.** The simulator and the protected part of a stored decision list, for the selected survey, each section as *always asked*, *expected to apply*, *not expected to apply*, *depends on what the customer says* or *information missing*, judged only from what is known at intake (`expected_sections`).

**Possible future extension, not built:** several independent survey executions for one customer, or several separately assigned surveys orchestrated in one call. No assignment table, parent-child case structure or multi-survey execution exists for it; it would be a new decision and a new checkpoint.

## 15. Milestone 3 implementation notes (1 Jan 2027)

- **One evaluator.** `modules/assignment/engine.py` (pure functions) serves intake, supervisor re-checks, saved test scenarios and the simulator. The simulator differs only in evaluating every rule and showing the synthetic values it was given.
- **Intake.** Validate against the live program version; evaluate calculated fields; evaluate the live rule set of that program version; check the chosen survey can be used; then, in one transaction: request, case, encrypted snapshot, assignment, case events, **decision**, audit. A replay returns the stored receipt; nothing is evaluated again.
- **Calculated fields.** A field left at the explicit value `UNRESOLVED` has no value for comparison: a rule that reads it is UNKNOWN and is blocked or skipped as configured. Values are stored as codes in the protected detail of the decision only.
- **Current assignment.** Replaced assignment rows are never altered, so the assignment in force is the one no later row replaces. A unique index on `supersedes_id` makes "replaced at most once" a database fact.
- **Test scenarios.** Expected and actual result are compared in full (outcome, survey, pending reason, deciding rule). They are judged against what is live and fits the program now; a temporary hold is ignored because it is an operational state, not a property of the rules. Required coverage (`ASN-014`) starts with the first enabled rule: a rule set with no rule sends every case to "Otherwise" and needs no example. Exact overlap is claimed only for comparisons on customer fields; a calculated field depends on the fields it is computed from, so such pairs are reported as "may both apply" and need no example.
- **Version-1 rule documents** keep their CP-02 behaviour, including pinning the seeded placeholder survey. A version-2 rule set requires a survey with questions.
- **Holds** are rows; the version row is untouched. `pinned_status` and `may_start_call` in `modules/assignment/service.py` are the status and the check that CP-05 and CP-08 must wire into call start (`SURVEY_VERSION_UNAVAILABLE`). CP-03 starts no call.
- **Unused shells.** An item whose every version was discarded before any went live is left out of lists unless `include_unused=true`. It is never deleted.
- **Fixture corrections.** A corrected fixture carries a higher `revision` in `seed/synthetic-cp03.json` and is published as a new version through the ordinary lifecycle; surveys follow the live version of what they pin. A draft in the way stops the loader unless `--replace-drafts` is given, which uses the ordinary Discard command.
- **Rate limiting.** Unchanged and configurable (`RATE_LIMIT_PER_MINUTE`, default 300 per person). The BFF asks for the same thing once per page load (React request cache), does not re-validate versions that are no longer drafts, and keeps frozen module and style content for 60 seconds per session. A refused page load shows a plain wait screen driven by `Retry-After`; a refused command is answered 429 with `Retry-After` and is never repeated automatically.

## 16. Owner decisions at the close of Milestone 3 (1 Jan 2027)

**Test examples: the expected result is the author's.** A test example is a synthetic customer, an optional survey named by the sending system, and the result its author expects: a survey, "the case waits" or "the request is refused". The service stores it as written and never rewrites it: not when rules, their order, conditions, calculated fields or surveys change. The simulator may suggest what the saved rules give; the interface shows the suggestion and fills the choice in only when the author asks, and the author may keep it or choose otherwise. Comparison:

| Expected | Compared with | Notes |
|---|---|---|
| A survey | The survey the rules **select** (`logical`), whatever its operational state | The deciding rule is compared only when the expectation names one (`rule_id` present; null means "Otherwise" or an explicit request) |
| The case waits | The resulting outcome | The reason is compared only when the expectation gives one |
| The request is refused | The resulting outcome | Only meaningful where sending systems may name a survey |

A failing example is `ASN-010` (error): it blocks Submit and, for an approved version, Publish. The result of every example carries `expected`, `actual`, `logical` and `survey_status`; the approver sees expected and actual in the release evidence. Required coverage (`ASN-014`) is judged on what the rules select. A rule set with no enabled rule needs no example (nothing is decided); once a rule exists, each enabled rule, "Otherwise", a missing-information case where a rule reads optional information, each **confirmed** overlap and, where sending systems may name a survey, a refused request must be covered.

**Overlap: confirmed or possible.** `ASN-007` with `exact: true` is a confirmed overlap (a customer exists for whom both rules apply) and needs an example showing which rule wins. `exact: false` is a possible overlap the analysis could not rule out (a calculated field, a grouped condition, free text or a decimal range is involved): it is shown as "may both apply" and needs no example, because the combination may be impossible. No general constraint solver is used.

**Three separate things.** (1) The survey the configured rules select. (2) Whether that survey can be given to a case now: `AVAILABLE`, `NOT_LIVE`, `PLACEHOLDER`, `ON_HOLD`, `INCOMPATIBLE`. (3) What happens to a case. A hold or a missing live version changes (2) and (3), never (1): it does not make a correct example fail, and a passing example never makes a held, withdrawn or unpublished version assignable. Intake, re-checks and manual selection all refuse it, as before.

**Publication checks, reconciled (AC-F005-012, AC-F005-015, `ASN-005`, `ASN-015`, F-12).**

| Situation | At Submit | At Publish |
|---|---|---|
| Selectable survey not live yet (not authored, not published, placeholder, withdrawn) | Warning `ASN-015`, acknowledged by the maker, in the release evidence | Allowed; cases selecting it wait |
| Selectable survey stopped being live after the review | not yet the case | Blocked (`ASN-015`: not reviewed in that state) |
| Live survey does not fit the program version | Error `ASN-005` | Blocked (`ASN-005`) |
| A test example fails, or does not fit the customer fields | Error `ASN-010` | Blocked (`ASN-010`) |
| Required coverage missing | Error `ASN-014` | Blocked |
| Target outside the list of surveys that can be selected; unreachable rule; duplicate position | Errors `ASN-004`, `ASN-006`, `ASN-002` | Blocked |
| Test-only survey under a program that is not test-only | Error `ASN-012` (cannot arise in stored data while the flag cannot be false) | Blocked |
| Malformed document or survey code | Error `ASN-001` | cannot be reached |

**Survey pick-lists.** The validation report of a rule set carries `survey_options`: every survey of the market in use, with its status, whether it fits the program version, and whether the rule set already lists it. Rule and "Otherwise" pick-lists offer surveys that fit and are live (or on hold, marked), plus those the program already lists; a survey that is not live yet is added deliberately under "More options" and is then offered, marked "not live yet". A survey that does not fit is never offered; where an existing rule already selects one it stays visible with its status and the error. Manual assignment of a case offers only surveys that can be assigned now. The list only shapes what is offered: every selection is validated by the service.

**Repeating groups in the simulator.** The synthetic-customer form edits repeating groups with the same schema-driven entry form as the manual request form: add, edit, remove; optional values left empty are left out; an optional list can be left out altogether, which is different from an empty list. Limits come from the program's own definition. No program-specific field exists in the platform.

**Verification retries in the preview.** `identity_failed_attempts` shows verification attempts that do not succeed as the verification questions asked again inside the one verification stage; at the rule's `max_attempts` the gate fails and the conversation ends as the rule says. Nothing else is repeated.

**Synthetic fixtures (single survey, several modules).** The order of selection rules must not leave out questions a customer needs. The demonstration surveys were corrected so that every insurance variant carries each conditional section its customers can need (the remote-sale survey gained the investment-linked and enhanced sections; the general survey gained the investment-linked section), and the general "value can go down" question is asked of participating-plan customers only, because investment-linked customers are asked it in the investment-linked module. All corrections are new versions published through the lifecycle; no frozen version was changed. A test derives the expected modules from the library's own conditions for every combination of the synthetic customer fields. Nothing about insurance is coded in the platform.

**Existing development data.** A fixture loader never replaces, discards, retires or overwrites configuration a person authored; a conflict is reported and that operation stops. Setting versions aside is possible only in the isolated test schema (backend AGENTS.md §7a).

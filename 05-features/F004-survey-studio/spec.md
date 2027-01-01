# F004 — Program configuration, Survey Studio and version governance

Revision 0.3.0 (1 Jan 2027, CP-03A baseline). **For owner approval; nothing implemented.** Incorporates the owner direction of 1 Jan 2027: simple by default, powerful when needed.

Status: Proposed | Checkpoint: CP-03 | Business requirement(s): BR-003, BR-012 | Dependencies: F001, F002, F003

## Objective
Let authorised business users configure callback programs, reusable question modules, conversation profiles and surveys through the application, and govern every change with versioning and maker-checker approval, so that routine changes need no developer and no database migration. The platform stays generic: nothing in it is specific to insurance.

## Scope
- **Program configuration:** identity and metadata, versioned input schema, program context, derived facts.
- **Survey Studio** (one authoring environment): module library, conversation profiles, survey composition, question editing, conditions and routing, preview, validation, generated routing graph.
- **Governance** for programs, modules, profiles, surveys and assignment rule sets: lifecycle, separation of duties, release evidence, history, differences, publishing.

## Exclusions
- The conversation engine, prompt compiler, model calls, audio, telephony and evaluation execution (CP-04 onward). CP-03 approval is static approval (CP-03.md).
- Voice, model and evaluation profile types; output schemas.
- A general form builder: the input-schema editor covers exactly the supported subset (ADR-017).
- Free-form state-machine or prompt editing, scripts and expressions.
- Approved compliance wording. All CP-03 content is synthetic and `test_only` (see [owner decisions](../../08-delivery/reviews/CP-03-owner-decisions.md)).

## Design references
[configuration-authoring.md](../../02-architecture/configuration-authoring.md) (normative design: lifecycle §2, modules §3, fact registry §4, survey definition §5, conditions §6.1–6.2, conversation behaviour §7, validation §8); [cp03-data-model.md](../../03-data/cp03-data-model.md); [contracts 0.4.0-proposed](../../04-contracts/README.md); mockups in [06-ui-ux/mockups/cp-03/](../../06-ui-ux/mockups/cp-03/).

## Functional requirements
FR-SUR-001..005 keep their approved identifiers; their statements are restated precisely here. The others are new. Interface wording follows configuration-authoring.md §11.2; the statements below use specification terms.

### Program configuration
| ID | Statement |
|---|---|
| FR-PRG-001 | A maker creates a program (code, market, title) and edits its draft version: description, owning unit, tags, program context notes and the manual-intake flag. Code and market never change after creation. `test_only` is always true in CP-03 and cannot be changed by any user or API call. |
| FR-PRG-002 | A maker edits the input schema in a structured editor covering the whole supported subset: objects to three levels, arrays of scalars or flat objects, string, integer, boolean, date and date-time leaves, required or optional, enums, length, range and pattern constraints, title, description and classification on every leaf, and the decimal value-type marker. Raw JSON is never required; a read-only JSON view is available. |
| FR-PRG-003 | Every schema change is a new program version stored as configuration data. No database migration, model change or deployment is needed. The draft shows a compatibility report against the published version (breaking changes for sources, lowered classifications, affected surveys). |
| FR-PRG-004 | A maker defines calculated fields (derived facts: named decision tables over input variables with a declared value set, a default and a data classification at least as high as the inputs read). The platform evaluates them deterministically at intake; they are available to assignment rules and survey conditions. |
| FR-PRG-005 | A program version and its assignment rule set are submitted, approved and published as one bundle. Creating a draft from an existing version can carry its rule set forward; rules invalidated by the schema change are reported before freeze. |

### Survey Studio
| ID | Statement |
|---|---|
| FR-SUR-001 | Makers create drafts of surveys (metadata: title, description, tags, focus), reusable modules and conversation profiles. Typed variables come from the program input schema and derived facts through the fact registry; each variable used in conversation has an exposure level. |
| FR-SUR-002 | Question types: yes/no, single choice, multiple selection, number, free text, plus statements. Each question is mandatory or optional and has wording mode (exact or paraphrase), conversation examples, agent instructions, clarification and decline handling, optional remedial explanation, optional server-side expected answer, and a rubric. |
| FR-SUR-003 | Freezing a draft creates an immutable snapshot with resolved module and profile versions and hashes, after validating references, fact producers, types, reachability, mandatory coverage, terminal paths, exposure and translations. Validation is available at any time for drafts. |
| FR-SUR-004 | Maker-checker lifecycle with author-facing statuses Draft, Waiting for approval, Approved – not yet live, Live, Replaced, Returned, Withdrawn and Archived. Authors act through Save draft, Preview and Submit for approval only. No author can approve; frozen versions are immutable; replaced, returned, withdrawn and archived versions are preserved. |
| FR-SUR-005 | A schema-driven synthetic sample form drives a preview of the composed survey with substitutions applied; backend-only values are never rendered. Submission requires the release evidence; approval is refused without it. |
| FR-SUR-006 | A module has a kind (opening, identity, standard, conclusion), ordered steps, a module-level applicability condition and, for identity modules, a gate. The library lists modules with their published version and where each version is used. |
| FR-SUR-007 | A survey is composed of ordered sections that reference exact module versions or are inline. Freezing copies the referenced content into the survey. Publishing a new module or profile version changes no survey; a maker updates a pin explicitly in a new draft after seeing the difference. |
| FR-SUR-008 | Applicability conditions on modules and questions, default next-question routing, answer-specific routes and compound conditions (all/any/not) use one declarative condition language with type-checked operators. Routes are forward-only. |
| FR-SUR-009 | Text fields accept variable tokens inserted from a picker, with fixed formatters and an author-defined fallback for absent optional values. Exposure rules are enforced by validation. |
| FR-SUR-010 | The composed survey is shown as a generated routing graph (frame states, questions, routes with conditions, applicability skips, gates, terminal outcomes), with validation findings linked to the nodes they concern. Authors do not edit the graph directly. |
| FR-SUR-011 | Version history for every artefact lists versions, states, authors, approver, dates and change notes. Any two versions of an artefact can be compared in a structural difference view, including module pin changes. |
| FR-SUR-012 | All authoring tasks are done through forms, pickers and builders with keyboard access; no task requires writing JSON, expressions, state definitions or code. |
| FR-SUR-013 | In Survey Studio an author adds a section, adds questions directly in a section, inserts a library module at any position with an explicit version, duplicates questions and sections, and reorders questions and sections. A survey can be started from an existing survey. Conditions can be set on a library module, on a section and on a question. |

### Conversation behaviour configuration
| ID | Statement |
|---|---|
| FR-CNV-001 | A conversation profile configures persona and role, system-level instructions, greeting and introduction, AI and recording disclosure wording, and language settings. |
| FR-CNV-002 | A profile configures response handling (acknowledgement, clarification limit, low-confidence confirmation), an ordered inactivity sequence with timings that ends the conversation, maximum duration, and wording for wrong number, callback request, refusal, opt-out, human handoff and conclusion. |
| FR-CNV-003 | Surveys define structured answers (stable keys, types, option values), evaluation instructions, indicator tags and guidance text for each platform outcome. |
| FR-CNV-004 | Platform rules, the disclosure step, the three gates, the standard handlers and their dispositions cannot be removed or altered by authors. Content created before the compliance decisions is `test_only` and selectable only by `test_only` programs. |

### Business-user simplicity (owner direction; measurable)
| ID | Statement |
|---|---|
| FR-UX-001 | **Simple by default.** A question needs only wording, answer type (default Yes/No), options where the type has them, mandatory or optional (default mandatory) and optionally when to ask. What happens next defaults to the next question that applies. A new survey starts with the default conversation style and, where that style requires it, its default verification module. Codes and answer names are generated. |
| FR-UX-002 | **Progressive disclosure.** Routing by answer, nested conditions, clarification, answer recognition, response handling, answer on file, assistant instructions, examples, things to listen for and indicators are collapsed groups, closed on first display, each showing a one-line summary when it has content. |
| FR-UX-003 | **Business language.** Author-facing screens use the interface terminology of configuration-authoring.md §11.2, show conditions as sentences and customer fields by label, and contain none of the denied technical terms. Identifiers, fingerprints and internal state names appear only in collapsed technical details on governance screens and in Program setup. |
| FR-UX-004 | **Guided correction and one workspace.** Every validation finding has a plain-language message and a link to the affected control. Survey authoring, conversation wording, evaluation guidance, preview and submission happen in Survey Studio without visiting other management screens. The nine owner journeys are automated with recorded action counts. |

### Governance
| ID | Statement |
|---|---|
| FR-GOV-001 | One lifecycle (states, transitions, guards) applies to programs, modules, profiles, surveys and rule sets. Content of a non-draft version cannot change; versions are never deleted. Enforced in the service and by database triggers. **Submit for approval is one atomic command** (validate, freeze, evidence, submit); a version with validation errors, including an invalid routing graph, cannot be frozen or submitted. Submit, approve and publish of a program version and its initial rule set are each atomic across both. |
| FR-GOV-002 | The approver of a version must not be an author of it (or of any version in its bundle), checked at decision time. Approval binds to the content hash the approver reviewed. |
| FR-GOV-003 | Submission stores immutable release evidence: validation report with acknowledged warnings, difference summary against the published version, resolved dependencies, test-scenario results, authors and hashes. |
| FR-GOV-004 | Publishing is atomic (new version Published, previous Superseded), runs the publish checks, and changes no existing case assignment. |
| FR-GOV-005 | Every lifecycle command is authorised server-side within the caller's market and program scope, writes a lifecycle event and an audit event in the same transaction, and uses optimistic locking. Failures leave no partial change. |

## Interfaces
- API: the `x-checkpoint: CP-03` operations in [openapi.yaml](../../04-contracts/openapi.yaml) 0.4.0-proposed (programs, modules, profiles, surveys, lifecycle commands, reviews, history, differences, graph, preview).
- UI: Design navigation group with Programs, Survey Studio (Surveys, Conversation profiles), Module library and Approvals. Screens in the CP-03 plan §UI/UX.

## Error and recovery expectations
Validation and authorisation failures leave no partial mutation. Concurrent edits are detected by `row_version` (409 `VERSION_CONFLICT`) and the editor offers reload or copy. Lifecycle failures return the problem codes in configuration-authoring.md §8.4. Every page has loading, empty, error and forbidden states.

## Completion gate
[acceptance-criteria.md](acceptance-criteria.md) and [test-scenarios.md](test-scenarios.md). ADR-006 and ADR-008 must be accepted and the CP-03 plan approved before implementation. Never marked accepted automatically.

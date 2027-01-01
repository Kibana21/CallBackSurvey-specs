# ADR-017 — Hybrid relational and JSON document storage for program-specific context and configuration

Status: **Accepted — owner direction, 31 Dec 2026** (CP-02 approval, §3). Applies from CP-02. Amends the logical data model's JSONB guidance; does not change ADR-003, ADR-013 or ADR-016.

## Context
CallBackSurvey is a generic, API-driven callback and survey platform. Insurance compliance callbacks are the first use case; satisfaction surveys, service follow-ups, appointment confirmations and others must reuse the same intake API and storage. CallBackSurvey is not a CRM, policy administration system, or customer/policy/agent master. Each external system keeps its own master records and submits the context a case needs. The owner requires that a new integration, or a simple change to its payload, must not require changes to PostgreSQL tables, SQLAlchemy models or Alembic migrations.

## Decision
1. **Relational columns hold only stable operational data:** internal and source identifiers, external request references, program/survey/rule version references, assignment references, lifecycle status, timestamps, cancellation state, foreign keys, row versions, and other fields needed for reliable filtering, indexing, joins, sorting or lifecycle control. **No program-specific business attribute** (for example policy reference, premium, product type, purchase date, policy term, replacement indicator) is ever a column in a core case table.
2. **Program-specific business context is a JSON document** (`variables` in the generic `CallbackRequest` envelope), defined by a **versioned program input schema**. The same envelope, endpoint and tables serve every program.
3. **Storage by sensitivity:**
   - JSONB (non-sensitive, structured): program input schemas (which carry field classifications), derived classification maps, configuration metadata, assignment-rule documents, masked context projections, and future survey definitions, question modules, rule conditions, conversation-state definitions and structured responses where appropriate.
   - Encrypted document: the validated context document (with the envelope contact field) is serialised as RFC 8785 JSON and encrypted with envelope encryption (ADR-018). The ciphertext is stored in `case_context_snapshots`. **Unmasked context is never duplicated in plaintext JSONB.** The masked projection contains only INTERNAL leaf values; every other leaf is `{"masked": true}`.
   - No generic key-value or EAV tables are introduced for variable business fields.
4. **Validated, never arbitrary:** every input schema must conform to the closed supported subset in `04-contracts/program-schemas/program-input.meta.schema.json`:
   - objects nested up to three levels, with `additionalProperties: false`;
   - arrays of scalars or flat objects, with a mandatory `maxItems`;
   - string, integer and boolean leaves, with bounded strings, enums, patterns and `date` / `date-time` formats;
   - a `title` and an `x-classification` on every leaf;
   - no `$ref`, `$id`, `$defs`, composition keywords, `number` type or remote resolution. Validation runs with no network access, no coercion and no defaults.

   Unknown fields and unclassified fields are rejected. The subset is exactly what the generated manual-intake form renders; there is no universal form builder.
5. **Schema evolution:** a new program, or a payload change, is a new program version with a new input schema. It is inserted as configuration data and needs no migration. Each case pins its program version, input-schema hash (and therefore its classification map), context snapshot and survey assignment, all immutable. Publishing a new version never invalidates or rewrites accepted cases. Replays are recognised by (source, external reference) and fingerprint, independent of the currently active version.
6. **Application-managed configuration (future):** the model lets authorised users define input variables and publish schema versions through the application (authoring UI in CP-03 or later) without Python changes. CP-02 provides only the minimal configuration tables, synthetic seed versions and runtime validation.
7. **Promotion to a column needs a decision:** a business field that must be independently searchable or reportable becomes a relational column (or a governed generated/indexed projection) only through a new ADR. It must justify classification, retention and indexing.

## Alternatives considered
- Program-specific columns or tables (a migration per integration; rejected).
- EAV/key-value tables (weak typing, poor validation and queries; rejected).
- Unvalidated free JSON (rejected: no data minimisation or classification control).
- Plaintext JSONB for context with column-level database encryption (rejected: duplicates sensitive data in plaintext to any database reader under the shared credential, ADR-016).

## Consequences
- Business context cannot be filtered or sorted in SQL (it is encrypted). Worklists filter on operational columns only. Reporting on context fields needs a governed projection (rule 7).
- Decimal business values are pattern-validated strings, never JSON numbers. This keeps canonical hashing, encryption and display exact; the UI renders them verbatim. Integers use `integer`.
- The JSON Schema subset is a contract. Extending it (for example decimals as numbers, or deeper nesting) is a contract change that needs form support and a meta-schema revision.
- Configuration documents in JSONB must be validated against their own versioned schemas before storage (input schemas against the meta-schema; rule documents against `assignment-rule-document.v<n>`). JSONB is never used to bypass validation.

## Verification
AC-F002-020..026 and AC-F003-013..014 (different programs, no core-table change, historical compatibility, replay after evolution, unclassified-field rejection, nested validation, no plaintext duplication, schema-driven form and rendering).

# Program input schemas (ADR-017)

Program-specific business context is a JSON document (`variables` in `CallbackRequest`). Each program version stores its input schema in `program_versions.input_schema` (JSONB). New programs and payload changes are new program versions, never database changes.

| File | Purpose |
|---|---|
| `program-input.meta.schema.json` | The closed supported subset that every program input schema must satisfy: nested objects ≤ 3 levels; arrays of scalars or flat objects with `maxItems`; bounded strings/enums/patterns, `date`/`date-time`, integers, booleans; `title` + `x-classification` on every leaf; `additionalProperties: false` everywhere. No `$ref`/`$id`/`$defs`, composition or `number`. The generated manual-intake form supports exactly this subset. |
| `POST_SALE_VERIFICATION.v1.input.schema.json` | Synthetic insurance compliance callback (D-02 field set, nested) |
| `POST_SALE_VERIFICATION.v2.input.schema.json` | Schema-evolution fixture: adds the mandatory `policy.riders` array |
| `SERVICE_FOLLOW_UP.v1.input.schema.json` | Synthetic non-insurance program with a different structure; no default survey (PENDING_ASSIGNMENT) |
| `assignment-rule-document.v1.schema.json` | Content of `assignment_rule_versions.rule_document` (allow-list + default) |

**Decimal values** (amounts, rates, sums assured) are `string` leaves with a bounded decimal `pattern` (e.g. `^\d{1,10}(\.\d{1,2})?$`) and a `maxLength`. The JSON `number` type is excluded from the subset. Values are therefore never parsed into binary floating point anywhere:
- they are fingerprinted and encrypted as the exact submitted string (RFC 8785 sees a string);
- the backend uses `Decimal` only if arithmetic is ever needed;
- the UI renders the string verbatim (no `parseFloat`, no locale reformatting) and collects it in a text input with `inputmode="decimal"` and the schema `pattern`.

A currency, where relevant, is a separate enum leaf.

Validation at intake: Draft 2020-12, no remote retrieval, no coercion or defaults, format checks for `date` and `date-time` only, errors reported as JSON Pointers without values. Field classifications follow [data-classification.md](../../03-data/data-classification.md). All content is synthetic; none of it is an approved real-customer field set.

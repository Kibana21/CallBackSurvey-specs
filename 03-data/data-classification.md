# Data-classification and masking register

Revision 0.2.0-proposed (CP-02A, 31 Dec 2026). Resolves CP00-044. Framework approved by the owner on 31 Dec 2026 (D-11) with refinements; **this finalised register is presented for approval with the CP-02A baseline.** Synthetic data only; it approves no real-data processing (OD-008).

## 1. Classes
| Class | Meaning | Storage | Staff exposure | Logs, audit details, events, outbox, errors |
|---|---|---|---|---|
| INTERNAL | Operational identifiers, controlled codes and statuses that carry **no information about an identifiable customer** | Clear (relational column or JSONB) | `case.read` | Opaque ids and controlled codes only |
| CONFIDENTIAL | Business information linked to a case and therefore to an identifiable customer, even when it does not name or contact them (policy facts, product, channel, flags such as replacement or selected client, service facts, scores, free-text notes) | Encrypted context document (ADR-018) | Masked under `case.read`; clear only with `case.read_context` (audited) | Never |
| PII | Directly identifies or contacts a person (name, phone number) | Encrypted context document | Masked under `case.read`; clear only with `case.read_context` | Never |
| SENSITIVE_PII | Identity-verification data (date of birth, identity numbers) | Encrypted; **not collected in CP-02** | Not exposed before an OD-002 decision | Never |

**Rules:**
1. Classification is **conservative**. A case-linked business attribute is CONFIDENTIAL unless it is demonstrably operational and says nothing about the customer. A field is never treated as non-sensitive merely because it lacks a name or contact number.
2. Every leaf of a program input schema must carry `x-classification`; an unclassified or unknown field fails validation (fail closed). The classification is part of the immutable program version and its hash, and each case keeps the classification of its pinned version.
3. Programs in CP-02 must not declare SENSITIVE_PII leaves (the configuration loader refuses them).
4. Masking convention: a protected leaf is returned as `{"masked": true}` with its pointer, label and class, and no value, length, prefix or suffix hint. Arrays containing any non-INTERNAL leaf are masked as a whole.
5. Unmasked context is never duplicated in plaintext JSONB or columns. The masked projection holds only INTERNAL values.
6. Sensitive information never appears in application logs, audit details, case events, outbox payloads, problem responses, masked projections, list/detail/timeline responses or unnecessary browser-visible data. The BFF fetches context server-side only when the user asks for it and sends it with `no-store`.
7. Hashes of protected values are keyed (HMAC, ADR-018); unkeyed hashes of such values are never stored.
8. The source projection (`SourceCaseView`) never includes context.

## 2. Envelope and case fields
| Field | Class | Notes |
|---|---|---|
| case_id, request_id, source_id, version ids, event ids, correlation_id | INTERNAL | Opaque UUIDs |
| program_code, market_code, survey_code, source_code | INTERNAL | Configuration codes |
| external_reference_id | INTERNAL — **conditional** | Must be an opaque, bounded integration identifier with no personal data (contract pattern excludes spaces and `@`; integration guidance forbids names, emails, phone, policy or identity numbers). Needed in clear as the dedupe key and staff search filter. **Not written to application logs**; audit details and events use `request_id`/`case_id` instead. |
| phone_number | PII | Only inside the encrypted document |
| status, assignment basis, assignment_reason, attention_reason, cancel reason_code, effective_outcome | INTERNAL | Controlled codes only. Never free text in projections, audit entries or events. |
| cancellation free-text note | CONFIDENTIAL | **Not accepted in CP-02** (structured `reason_code` only). If introduced later it is stored encrypted and shown only with `case.read_context`. |
| actor references | INTERNAL | Opaque ids; never names or emails |
| payload_hash | INTERNAL | Keyed HMAC |
| source identity binding (issuer, client_id) | INTERNAL | Not a secret; no secrets stored |

## 3. Synthetic program `POST_SALE_VERIFICATION` (v1, v2) — [schema v1](../04-contracts/program-schemas/POST_SALE_VERIFICATION.v1.input.schema.json)
| Pointer (under `variables`) | Class |
|---|---|
| /customer/name | PII |
| /customer/preferred_language | CONFIDENTIAL |
| /policy/policy_reference | CONFIDENTIAL |
| /policy/product_type | CONFIDENTIAL |
| /policy/sales_channel | CONFIDENTIAL |
| /policy/premium/amount, /currency, /payment_frequency | CONFIDENTIAL |
| /policy/purchase_date | CONFIDENTIAL |
| /policy/policy_term_years | CONFIDENTIAL |
| /policy/is_replacement | CONFIDENTIAL |
| /policy/riders[] (v2 only: rider_code, sum_assured) | CONFIDENTIAL |
| /selected_client | CONFIDENTIAL |

Not collected: date of birth, agent attribution (D-02). These are program-specific variables, never core columns (ADR-017).

## 4. Synthetic program `SERVICE_FOLLOW_UP` (v1) — [schema](../04-contracts/program-schemas/SERVICE_FOLLOW_UP.v1.input.schema.json)
| Pointer | Class |
|---|---|
| /customer/display_name | PII |
| /service_request/ticket_reference, /category, /channel, /closed_at | CONFIDENTIAL |
| /follow_up/topics[], /follow_up/previous_score | CONFIDENTIAL |
| /campaign_code | INTERNAL (operational campaign identifier; no customer information) |

## 5. Review
Each new program version's classification map is reviewed as part of its approval (CP-03 maker-checker). In CP-02, the seeded classifications above are the owner-approved baseline.

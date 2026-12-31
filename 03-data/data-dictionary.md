# Data dictionary — key contract fields
| Field | Type / validity | Classification / processing |
|---|---|---|
| organisation_id | UUID of the single configured organisation | Internal scope (ADR-013) |
| source_id | UUID from authenticated machine mapping, never trust override | Internal |
| external_reference_id | Non-empty string <=128, unique per source | Internal reference |
| market_code | ISO alpha-2 uppercase; initial SG | Program routing |
| program_code | Stable uppercase key <=64 | Approved active program |
| phone_number | E.164 for actual telephony; synthetic test numbers only in controlled mode | PII, not in telemetry; no dial in browser |
| variables | JSON object, match selected program input schema, reject unknown where schema prohibits | Mixed sensitivity; minimise and restrict |
| case_id / attempt_id / session_id | Opaque UUID | Correlation, scoped permission |
| payload_hash | Canonical request digest | Protected; not dedupe on PII |
| version_hash | Immutable canonical configuration digest | Audit lineage |
| status | Enumerated case lifecycle | Independent of outcome |
| technical_disposition | Enumerated attempt result; nullable pre-final | Provider/transport evidence |
| conversation_disposition | Enumerated conversation result | Validated events |
| outcome | PASS / REVIEW / ESCALATE / UNVERIFIABLE / null (not determined); INCOMPLETE is not an outcome | Rules-derived per evaluation run; not confirmation |
| effective_outcome | Same enum; projection across attempts (state-machines.md §5) | Unresolved validated findings never erased by later attempts |
| run_status | NOT_STARTED / IN_PROGRESS / COMPLETE / INCOMPLETE / UNVERIFIABLE | Survey run completion |
| finding_validation_status | CANDIDATE / VALIDATED / NOT_VALIDATED | In-call flags always CANDIDATE |
| finding_resolution | UNRESOLVED / CONFIRMED / DISMISSED / INCONCLUSIVE | Set only by human review decision |
| amount | Decimal string on API, decimal storage; currency explicit ISO code | Do not expose expected recall value |
| response_status | ANSWERED / DECLINED / UNCLEAR / NOT_APPLICABLE / UNANSWERED / UNVERIFIABLE | Distinguish from flag |
| flag | OK / CONCERN / RED_FLAG / UNASSESSED | In-call value is a candidate; authoritative value comes from post-call evaluation |
| start_offset_ms/end_offset_ms | Integers >=0, end>=start, monotonic attempt time | Evidence seek bounds |
| recorded_at | RFC3339 UTC | Backend event timestamp |
| actor | staff/system/source/anonymous opaque ID + type | Audit; never name/email |
| role_code / permission | Codes from access-control-model.md | Seeded by migration |
| correlation_id | 1–128 chars `[A-Za-z0-9._-]`; generated UUID if absent/invalid | Echoed in `X-Correlation-ID`, problems, audit |
| evidence_state | PENDING / COMPLETE / PARTIAL / MISSING / DELETED | Missing not PASS |
| decision_reason | Required reviewer justification | Protected |
| duration_ms | Integer >=0, known/unknown explicit | Operational |
| cost | Decimal + currency + source estimate/billed | No unverified default rates |

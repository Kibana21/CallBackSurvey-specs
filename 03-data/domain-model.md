# Domain model

Core relations (IDs are internal opaque UUID unless noted):
```mermaid
erDiagram
 ORGANISATION ||--o{ SOURCE_SYSTEM : registers
 ORGANISATION ||--o{ ROLE_ASSIGNMENT : grants
 ORGANISATION ||--o{ AUDIT_EVENT : records
 SOURCE_SYSTEM ||--o{ CALLBACK_REQUEST : submits
 CALLBACK_REQUEST ||--|| CALLBACK_CASE : creates
 CALLBACK_CASE ||--|| CASE_CONTEXT_SNAPSHOT : owns
 CALLBACK_CASE ||--o{ CASE_ASSIGNMENT : pins
 PROGRAM ||--o{ PROGRAM_VERSION : releases
 SURVEY ||--o{ SURVEY_VERSION : releases
 SURVEY_VERSION }o--o{ BLOCK_VERSION : pins
 CASE_ASSIGNMENT }o--|| PROGRAM_VERSION : references
 CASE_ASSIGNMENT }o--|| SURVEY_VERSION : references
 CALLBACK_CASE ||--o{ CALL_ATTEMPT : tracks
 CALL_ATTEMPT ||--o{ VOICE_SESSION : connects
 CALL_ATTEMPT ||--o| SURVEY_RUN : executes
 SURVEY_RUN ||--o{ RESPONSE_REVISION : captures
 CALL_ATTEMPT ||--o{ RECORDING : has
 CALL_ATTEMPT ||--o{ TRANSCRIPT_SEGMENT : has
 CALL_ATTEMPT ||--o{ EVALUATION_RUN : evaluated
 EVALUATION_RUN ||--o{ FINDING : reports
 CALLBACK_CASE ||--o{ REVIEW_TASK : assigned
 REVIEW_TASK ||--o{ REVIEW_DECISION : records
 REVIEW_DECISION }o--o{ FINDING : resolves
```

A case is the obligation, not a customer master/policy. Request original body stored protected/minimised per policy, canonical hash for dedupe. Context snapshot immutable; updates require authorised new case/revision semantics, not overwriting original. Assignment versions immutable once used; reassignment explicit and audited. Attempt can be no-answer without survey run; connected attempt begins run per config. A session can restart only by policy; events correlated to actual session. Initial each attempted survey run independent, no cross-call response carry-over. Evaluation can run again without redial; runs versioned and distinct from human review. In-call flags are candidate findings; post-call evaluation validates findings; review decisions set finding resolution without modifying evaluation runs. The case effective outcome is a projection across attempts (state-machines.md §5). Every scoped aggregate carries organisation_id (single enterprise organisation, ADR-013). Survey versions are composed from pinned block versions at authoring time; case assignment references exactly one approved survey version (ADR-008). Metrics derive from case/attempt/run/finding facts with denominators explicitly described.

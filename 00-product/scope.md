# Scope and release boundaries

## In scope
API and manual synthetic test intake; case snapshots; authoring (programs, reusable blocks, surveys, variables, rules, call/voice/evaluation profiles); assignment; conversation state and tool validation; browser voice initially; durable call attempts, recordings, transcripts and answers; deterministic disposition and compliance rules; human review; operational queues; webhooks and result API; QA, audit and security; later approved telephony and scale.

## Out of scope
Customer master, CRM, policy administration, selling agent master, sales transaction execution, full contact centre replacement, general-purpose arbitrary agent builder, autonomous investment advice, autonomous final mis-selling finding or other adverse customer decisions. No external customer data synchronisation is needed: upstream supplies the case snapshot. Singapore first, retain market_code. Designed for a single enterprise organisation with an organisation scope dimension (ADR-013); no SaaS multi-tenancy (tenant onboarding, per-tenant isolation/keys, cross-organisation administration) until a separate ADR is approved.

## Release policy
- First end-to-end release: controlled browser calls using synthetic or approved test profiles. A test call cannot be counted in production reporting.
- Real outbound calls only after telephony, contact authorisation, recording disclosures and approved identity process, provider processing/residency, human review policy, retention, security and go-live gates are agreed.
- Case assignment selects an approved survey version; reusable blocks are composed at authoring time and conditional applicability executes inside the approved survey (ADR-008).
- In-call AI flags are candidates; automated post-call evaluation is authoritative; human review decisions are separate (ADR-009).
- Initial structured survey is backend-controlled; prompt-driven and hybrid are supported concepts. Optional prompt-only programs may be introduced later; do not bypass mandatory gates.
- No cross-call answer carry-over by default; a retry starts a new survey run against the pinned case snapshot unless separately approved. Preserve prior answers and findings.
- No auto-closure based on PASS until compliance approves it. Default initial case closure is human-authorised.
- Call window, retry limit, SLA, concurrency, permissible languages, test recipients and retention are program policy/configuration, with production values pending owner approval.

## Open questions
Approved Singapore identity checks and permitted data, AI disclosure and recording/consent handling, whether opt-out ends or routes to human, scope of human sign-off, model region and approved provider quotas, language coverage and translations, Genesys interface/dialler ownership, retry/calling window policy, reporting retention and deletion/legal hold, SSO integration and roles, production SLO and evaluation thresholds. See the decision register; these are not regulatory assertions.

# Business Requirements Document (BRD)

## Background
A browser-native voice demo conducts post-sale verification of synthetic Singapore insurance scenarios using Gemini Live, captures responses and replay. It lacks persistent business workflow, integration intake, controlled versioning, robust evidence, authorisation, operational scale and real telephony. Build a standalone callback system of record around the demo. See product vision and scope.

| ID | Business requirement | Measure / owner intent |
|---|---|---|
| BR-001 | Authorised upstream systems can submit callback requests without CRM integration. | Stable case reference; repeat request safe |
| BR-002 | Operations can trace every case and attempt from intake to closure. | Complete history including failed attempts |
| BR-003 | Compliance authors can define and approve reusable, versioned surveys and profiles. | No code redeploy for approved content |
| BR-004 | Applicable survey and rules are selected consistently and explainably. | Assignment reason and effective versions recorded |
| BR-005 | Voice agent conducts controlled, natural conversation; business gates are validated independently. | No mandatory state skipped; interruption support |
| BR-006 | Every recorded response has revision history and evidence lineage. | Timestamped replay; missing evidence explicit |
| BR-007 | Evaluation produces validated findings and explainable outcomes. | Separate technical, conversation and business statuses |
| BR-008 | Human reviewers investigate, override with reason and close cases. | Original AI outputs preserved |
| BR-009 | Access to PII, evidence and config is controlled and auditable. | Least privilege and audit access |
| BR-010 | System is resilient and observable; provider-specific implementation does not own business state. | Recovery, correlation, retries; no double dial |
| BR-011 | Scheduled outbound contact is policy-compliant and retryable. | Only approved windows, authorised contact, caps |
| BR-012 | Surveys and model settings can be tested before publication; regressions detected. | Immutable staging, golden scenarios, release record |
| BR-013 | Operations, compliance and technology teams can report appropriate measures. | Explicit denominators and access controls |
| BR-014 | Upstream requesters can obtain results and status asynchronously. | Idempotent API/webhook, deliveries auditable |

Scope/go-live conditions, roles and open decisions are specified in 00-product. No production legal requirement or automated PASS permission is asserted by this document.

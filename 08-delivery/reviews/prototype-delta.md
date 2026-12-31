# Prototype → baseline delta register (DRAFT)

| Item | Value |
|---|---|
| Purpose | CP-00 gate item 1: "Owner reviews baseline, source/target differences". Resolves review finding CP00-055. |
| Source | `99-references/prototype/google-live-requirements.md` (GoogleLive prototype, 24 Nov 2026) |
| Target | Specs baseline 0.1.0-proposed, git `7e539f3`; **updated for 0.2.0-proposed** (see section below) |
| Status | **Draft, proposed by the implementation agent.** Every *Changed*, *Dropped* or *Gap* row needs an owner decision. |
| Companion | [CP-00-spec-review.md](CP-00-spec-review.md) |

## v0.2.0 updates (supersede the row statuses below where they differ)
| Prototype | v0.2.0 disposition | Target |
|---|---|---|
| FR-S4 `roleplay_tips` | **Retained** as Test Lab scenario metadata, never a survey field | F012 spec, FR-QA-001 |
| FR-S4 `focus` | **Retained** as survey metadata | survey-definition schema `metadata.focus`, FR-SUR-001 |
| FR-S5 composition | **Changed**: blocks composed at authoring time; assignment selects an approved survey version; conditional applicability inside the survey | ADR-008, FR-ASN-001, F005 |
| FR-A1–FR-A11 | **Retained** as BEH-001..BEH-011 (persona name/identity/brand pending OD-002) | conversation-behaviour-requirements.md, FR-CON-006 |
| FR-A3 English records | **Retained** (BEH-003): English answers plus the original-language transcript | BEH-003 |
| FR-T1 / FR-O2 grading | **Changed**: in-call flags are candidates; post-call evaluation is authoritative; INCOMPLETE is a run status | ADR-009, state-machines.md §3–5, compliance-policy-baseline |
| FR-T2 | **Retained** (BEH-012) | FR-CON-006 |
| FR-L1 / FR-L9 warm line | **Pending** (BEH-026), decided after SPIKE-01 | BEH-026 |
| FR-L3 | **Retained** (BEH-023) | FR-VOC-005 |
| FR-L5 VAD defaults | **Retained** as defaults (BEH-021) | FR-VOC-005 |
| FR-L6 echo gate | **Retained** (BEH-022, browser only) | FR-VOC-005 |
| FR-L7 900 s cap | **Retained** as default (BEH-024) | FR-VOC-005 |
| §9.7 credential in folder | **Open owner action** (CP00-001); the file is retained at the owner's direction and must not be accessed by agents | security-architecture "Credentials hygiene" |
| Q1 | **Resolved direction**: single enterprise organisation with organisation scope | ADR-013 |
| P4 / P5 data fields (DOB, agent) | Still a gap; due before CP-02 | CP00-006 |

## Status key
| Status | Meaning |
|---|---|
| **Carried** | Kept with equivalent intent (possibly strengthened). |
| **Changed** | Intent kept but behaviour deliberately different. Owner confirms. |
| **Deferred** | Planned for a later checkpoint. |
| **Dropped** | Not carried forward. Owner confirms the drop is intentional. |
| **Gap** | Not addressed, and no recorded decision. Needs a target home or an explicit drop. |
| **Open** | An open question that is still unresolved. |

---

## 5.1 Call scripts and question bank

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| FR-S1 | Reusable question blocks | FR-SUR-001; glossary "Question block"; `survey_block_refs` | Carried | The survey-definition schema has no block construct (CP00-028). |
| FR-S2 | Question: id, text, check, red_flag_if, missell | FR-SUR-002; survey-definition schema | Changed / Gap | `check`, `red_flag_if` and `missell` are missing from the schema (CP00-028). |
| FR-S3 | Profile placeholders; missing value → `[unknown]` | FR-CON-002; AC-F006-002 | Changed | `[unknown]` fallback replaced by compile-time rejection of undefined variables. Variable access tiers (IMMEDIATE / POST_VERIFICATION / BACKEND_ONLY) added. |
| FR-S4 | Script fields incl. profile, focus, roleplay_tips | Program + survey + profiles (FR-SUR-001); context snapshot (FR-INT-004) | Changed | Profile becomes the upstream-supplied snapshot. `focus` has no home. `roleplay_tips` dropped (CP00-009). |
| FR-S5 | Fixed composition order: identity → channel → FNA → product → commitments → conduct → free-look → closing | FR-ASN-001; compliance-baseline conversion inventory | Changed | Conditional module composition; governance risk (CP00-031). The canonical order is not stated anywhere. |
| FR-S6 | Scripts hot-loaded from disk; unknown id → `ilp_f2f_missell` | FR-SUR-004, ADR-006; business-workflows; FR-ASN-002 | Changed / Dropped | Hot reload replaced by versioned maker-checker publish. The default-script fallback is **deliberately removed** (PENDING_ASSIGNMENT instead). |
| Blocks table | 16 blocks, ~50 questions | compliance-policy-baseline (rebuild in CP-03) | Deferred | Question wording must be compliance-approved; prototype text is reference only. |
| §5.2 | Six demo scenarios | Conversion inventory; test-strategy ("expand per six demo scenarios") | Deferred | Not yet in `synthetic-scenarios.json` as explicit scenarios. |

## 5.3 Voice agent behaviour

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| FR-A1 | Persona "Mei Ling", AIA CVU officer, Singaporean tone | FR-VOC-004; security-architecture ("do not imply human officer identity") | Changed | Implicit reversal with no recorded decision (CP00-004). |
| FR-A2 | Opening: greet, introduce, purpose, "call is recorded", good time? | business-workflows Execute; GREETING/DISCLOSURE states; OD-002 | Changed | AI disclosure added. Approved wording pending (OD-002, CP00-047). |
| FR-A3 | Mirror language (zh/ms/ta); records always in English | OD-005 (default: human route); FR-CON-004; G008 | Changed / Gap | Interim default blocks the vulnerable-client scenario. The English-record rule has no target (CP00-033). |
| FR-A4 | One question at a time; may merge/reorder; never read check notes | conversation-engine runtime (one at a time; out-of-order speech = candidate) | Carried / Changed | Reorder freedom narrowed. "Never read rubric" implied by scoped context but not stated. |
| FR-A5 | Recall questions open-ended; explain afterwards | compliance-baseline (expected value backend-only); NFR-SEC-004; AC-F006-002 | Carried | Strengthened: the expected value never enters model context. |
| FR-A6 | Varied acknowledgement; one gentle follow-up; neutral, never accuse agent | `max_clarifications`; runtime step 5 ("do not accuse") | Carried / Gap | Acknowledgement behaviour has no testable requirement (CP00-035). |
| FR-A7 | Remedial explanation (free-look, misunderstandings) | FR-SUR-002 "remedial text"; compliance-baseline (approved content only) | Changed | Must come from approved versioned content. The schema has no remedial field (CP00-028). |
| FR-A8 | Declined → answer "declined", flag `concern` | data-dictionary `response_status = DECLINED`; compliance-baseline rule 1/G005 | Changed | Declined is now distinct from flag. Refusal can lead to UNVERIFIABLE rather than REVIEW (CP00-007). |
| FR-A9 | No repetition; filler → wait / "take your time" | `wait_for_customer` tool; G006 | Carried / Gap | The no-repetition rule has no requirement (CP00-035). |
| FR-A10 | Close; "a colleague will follow up"; no refund promise; then finish | CONCLUSION state; runtime step 7; tools ("must not promise action before success") | Changed | Finishing is gated by the backend completion gate, not model choice. |
| FR-A11 | Never mention tools, flags or scoring | — | Gap | Add to behaviour profile (CP00-035). |

## 5.4 Answer capture (`record_answer`)

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| FR-T1 | `record_answer(question_id, answer, flag, note)`; model grades flag | Tool `record_answer` (candidate); F009 post-call classification | Changed | Grading authority moves post-call; in-call flag role undecided (CP00-032). There is no tool schema (CP00-030). |
| FR-T2 | Tool called silently before agent speaks again | — | Gap | Provider/behaviour requirement not captured. |
| FR-T3 | Unknown id → error listing valid ids; invalid flag → `concern` | FR-CON-003 (validate and reject) | Changed | Silent coercion of invalid flags dropped. Error payload undefined. |
| FR-T4 | Re-record overwrites; identical repeat → `already_recorded` | FR-CON-003; `response_revisions`; G007 | Changed | Overwrite replaced by append-only revisions with the original kept. Idempotent duplicate carried. |
| FR-T5 | Returns `next_question_id`, `remaining_count`, `all_done` | `get_next_question` tool; backend chooses next state | Changed | Return contract undefined (CP00-030). |
| FR-T6 | Answers streamed to UI live | frontend-architecture live view; CP-05 browser console checklist | Carried | — |

## 5.5 Outcome scoring (`finish_survey`)

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| FR-O1 | `finish_survey(summary, missell_assessment)` | `complete_survey` tool; FR-EVAL-004 summaries | Changed | LLM mis-selling reasoning becomes protected evaluation output, not the outcome. |
| FR-O2 | red_flag → ESCALATE; concern/unanswered → REVIEW; else PASS | compliance-baseline rule priority; F009 | Changed | UNVERIFIABLE and INCOMPLETE added; mapping ambiguous (CP00-007). |
| FR-O3 | Mis-selling suspected: ≥1 red flag or ≥2 concerns on missell questions | compliance-baseline rule 6; F009 | Carried (pending approval) | "Suspected" only. Needs a missell flag in the schema (CP00-028). |
| FR-O4 | Result JSON file with full fields | `evaluation_runs`, `findings`; Result API; program-output schema | Changed | File storage replaced by DB. External projection minimised (CP00-040). |
| FR-O5 | Idempotent finish (`already_saved`) | FR-EVAL-003; G012 | Carried | Prototype evidence: 8 duplicate files in 9 s. |

## 5.6 Call lifecycle

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| FR-L1 | Warm line pre-opened; recycled after 300 s | — | Dropped (implicit) | Not mentioned. Affects first-greeting latency (NFR-PERF-002). Confirm the drop or carry it for browser mode. |
| FR-L2 | Start: `call_id` format, folder, kickoff turn | FR-VOC-003 (attempt/session before media); opaque UUIDs | Changed | — |
| FR-L3 | Mic audio dropped before Start | — | Gap | Minor. Should be a transport requirement (privacy). |
| FR-L4 | Barge-in: `interrupted`, flush queued audio | FR-VOC-002; G009 | Carried | Strengthened: track delivered audio offsets. |
| FR-L5 | VAD: low sensitivity, 200 ms prefix, 700 ms silence | FR-VOC-002 ("handle VAD"); profiles | Changed | Configurable, but there are no default values and the prototype tuning is lost. |
| FR-L6 | Browser echo gate (RMS < 0.02 while bot speaks) | — | Gap | Not in voice-runtime audio processing. |
| FR-L7 | Hard cap 900 s | FR-VOC-004 (configurable call duration) | Changed | No default stated. |
| FR-L8 | End by user/disconnect/cap; meta always written; INCOMPLETE | FR-VOC-003; FR-EVD-001; runtime step 7 | Carried | Strengthened. |
| FR-L9 | New warm line after a call | — | Dropped (implicit) | Follows FR-L1. |

## 5.7 Recording, transcript and storage

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| FR-R1 | Live transcription both sides; partials to UI; offsets and speaker | FR-EVD-003; TRANSCRIPT_SEGMENT_FINALIZED | Carried | Partial-text streaming is implied, not specified. |
| FR-R2 | Browser MediaRecorder mixed track uploaded (200 MB cap, id regex) | FR-EVD-002; ADR-010; voice-runtime | Changed | **Deliberately replaced** by server-side media-boundary capture with separate tracks preferred. |
| FR-R3 | `meta.json` per call | `call_attempts`, `voice_sessions`, `call_events`, `transcript_segments` | Changed | — |
| FR-R4 | `responses/` final result per completed call | `evaluation_runs` | Changed | — |

## 5.8 Operations console

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| FR-U1 | Three columns, AIA branding, phone width | design-system (original UI, authorised brand only); NFR-ACC-001 | Changed | Branding pending CP00-004. |
| FR-U2 | Script list + recorded calls with outcome chips | Survey Studio; Call History (screen inventory) | Changed | Split into separate screens. |
| FR-U3 | Client profile card incl. policy facts | Case detail (masked, permissioned) | Changed | PII masking added. |
| FR-U4 | Call bar: avatar, REC, timer, Start/End, chat transcript | Browser test console (CP-05) | Carried | Avatar is a persona decision (CP00-004). |
| FR-U5 | Checklist with flags, progress, outcome banner | Browser test console; Call detail question cards | Carried | — |
| FR-U6 | Replay restores profile, checklist, transcript, audio | Call detail (CP-05); FR-EVD-004 | Carried | Strengthened: audited, expiring playback. |

## 5.9 API

| Prototype | Summary | Target | Status | Notes / review ref |
|---|---|---|---|---|
| `GET /api/surveys` etc. | Unauthenticated REST + static audio | `openapi.yaml` v1 | Changed | All replaced. Unauthenticated static audio removed. |
| `WS /ws?survey=` | Media + JSON events (`ready`…`error`) | contracts README ("streaming contracts elaborated later") | Deferred | Needed before CP-05 (CP00-015). |

## 7. Non-functional (as built)

| Prototype | Target | Status | Notes |
|---|---|---|---|
| Latency (warm line, 100 ms frames) | NFR-PERF-002 | Changed | Measured target replaces the design trick. |
| Cost (15-min cap, idle close) | FR-VOC-004; FR-RPT-003 | Carried | Default values not set. |
| Config env vars | backend-architecture (validated boot config) | Carried | — |
| Runtime Python 3.12+, Chrome localhost | ADR-001 | Carried | Version pin (CP00-016). |
| Cloud: GCP SA + Vertex AI | OD-003, OD-012 | Open | Key exposure (CP00-001). |
| Auditability | NFR-AUD-001; F008 | Carried | Strengthened. |

## 9. Prototype gaps and risks

| Gap | Summary | Target | Status |
|---|---|---|---|
| §9.1 | Identity not really verified | FR-CON-001/005; ADR-005; `verify_identity`; G004 | Addressed in design |
| §9.2 | Noisy transcript recorded as answer | FR-CON-004; G006 | Addressed in design |
| §9.3 | Declining everything scores only REVIEW | compliance-baseline rule 1; G005 | Addressed, pending CP00-007 |
| §9.4 | Flag consistency depends on LLM | F012 FR-QA-002/003; NFR-QUAL-001 | Addressed in design |
| §9.5 | `answers[]` raw log vs final | `response_revisions` + latest projection | Addressed in design |
| §9.6 | Recording depends on browser | FR-EVD-002; ADR-010 | Addressed in design |
| §9.7 | No auth; PII plain text; SA key in folder | F001; NFR-SEC-001–003 | Design addressed. **Key still present (CP00-001).** |
| §9.8 | Single process, in-memory sessions | ADR-002/003; NFR-REL-001 | Addressed in design |
| §9.9 | Data residency (us-central1) | OD-003; NFR-DATA-002 | Open (CP00-045) |
| §9.10 | README stale path | — | Not applicable (prototype only) |
| §9.11 | Replay selector UI bug | screen-inventory ("not copied") | Addressed |

## 10. Production requirements

| P# | Summary | Target | Status | Notes |
|---|---|---|---|---|
| P1 | Telephony, windows, retries, voicemail, reschedule | F011, F014 (CP-08); OD-006/007 | Deferred | — |
| P2 | *Pull* new policies from PAS; auto script selection | ADR-004 (upstream *push*); F002; F005 | Changed | Integration direction reversed by design. Required fields gap (CP00-006). |
| P3 | Compliance-owned editor, versioning, approval | F004; FR-SUR-004; FR-ASN-003 | Carried | — |
| P4 | Deterministic identity (name + DOB); no skipping; rule-based hard red flags | FR-CON-001/005; FR-EVAL-002 | Carried / Gap | DOB not in input schema (CP00-006). Hard-red-flag rule type not in schema (CP00-028). |
| P5 | Case workflow; mis-selling linked to selling agent (Balanced Scorecard) | F010; FR-RPT-002 | Carried / Gap | No agent field anywhere (CP00-006). |
| P6 | Reporting by product/channel/agent; rates; length; cost | F013 (CP-09) | Deferred | Agent dimension depends on CP00-006. |
| P7 | SSO/RBAC, encryption, audit, retention, PII masking, consent | F001; NFR-SEC/AUD/DATA; OD-001/008 | Carried | Matrix missing (CP00-043). |
| P8 | Regression role-play set; flag accuracy; human PASS sample | F012; FR-REV-001; OD-004 | Carried | — |
| P9 | Stateless workers, persistent state, concurrency, session-drop recovery | ADR-002; NFR-REL-001; NFR-PERF-001; voice-runtime | Changed | Mid-call recovery deferred; pilot fails closed. |

## 11. Prototype open questions

| Q# | Question | Target | Status |
|---|---|---|---|
| Q1 | AIA only or several insurers? | scope.md (no multi-insurer tenancy) | Open (CP00-005) |
| Q2 | Telephony provider; recognised caller ID? | OD-006 (Genesys assumed) | Open |
| Q3 | Fully automated PASS acceptable? | OD-004; pilot default human closure | Open (default set) |
| Q4 | Synthetic accent acceptable; must disclose AI? | OD-002; security-architecture | Open (CP00-004) |
| Q5 | us-central1 acceptable; fallback provider? | OD-003; ADR-007 | Open |
| Q6 | Formal Malay/Tamil support? | OD-005 | Open (CP00-033) |

---

## Owner confirmations requested (v0.2.0)
1. Confirm the intentional removals: default-script fallback (FR-S6), browser-upload recording (FR-R2), overwrite-on-correction (FR-T4), flag coercion (FR-T3), PAS pull (P2).
2. Decide the warm line (BEH-026) after SPIKE-01. Role-play tips and `focus` are now retained.
3. Confirm the BEH-001..BEH-026 set as the retained behaviour baseline. Persona name, voice and brand remain under OD-002.
4. Resolve the open prototype questions Q2–Q6 through the decision register (Q1 has a direction: ADR-013).

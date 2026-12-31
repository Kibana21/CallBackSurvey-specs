# Initial insurance compliance policy (proposed, not regulatory approval)
Source: user prototype google-live-requirements.md and agreed production controls. AIA Singapore post-sale verification is the initial use case. Compliance owner must approve exact questions, identity means, AI/recording disclosures, selected-client criteria, language versions, permitted contact policy and evaluation before real use. Do not assert regulations or mandatory practices from prototype assumptions alone.

## Prototype conversion inventory
| Demo survey | Modules to map into structured authoring |
|---|---|
| ilp_f2f_missell | common identity/FNA/commitments/conduct/free-look/closing + F2F + ILP |
| ilp_nftf_digital | common + NFTF + ILP |
| ilp_selected_client | common + F2F + ILP + selected client |
| ip_roadshow | common + roadshow + IP |
| par_bancassurance | common + bank + PAR |
| wholelife_replacement | common + replacement + approved whole-life block |

Keep existing synthetic names/test facts and original question bank descriptions only as reference; build approved question IDs, rubric and versioned branch logic in CP-03. No implied access to original JSON question bank/code beyond provided spec. Prototype module combinations are pre-composed into approved survey versions at authoring time; assignment selects among approved versions using product, sales channel and explicit selected-client and replacement inputs (ADR-008); conditional applicability executes inside the selected survey. Risk/profile classification governed by business rules, not model speculation.

## Proposed rule priority (v0.2.0, owner/compliance approval required before CP-06)
Five dimensions are kept separate (state-machines.md): case lifecycle, attempt lifecycle/dispositions, survey run status (COMPLETE / INCOMPLETE / UNVERIFIABLE), automated business outcome per evaluation (PASS / REVIEW / ESCALATE / UNVERIFIABLE, or null = not determined), and human review decisions. INCOMPLETE is a **run status**, not an outcome. In-call flags are candidates; post-call evaluation produces validated findings; human decisions resolve findings without modifying automated results.
1. Identity/disclosure/essential verification not passed, or customer refuses essential verification => run UNVERIFIABLE, outcome UNVERIFIABLE; no policy disclosure; human/contact policy path. Candidate findings from an unverified person are retained with evidence but are not validated findings.
2. One or more validated, evidence-linked RED_FLAG findings on a verified customer's applicable question => outcome ESCALATE, even if the run is INCOMPLETE; route human. No assertion of confirmed mis-selling.
3. One or more validated CONCERN findings, or validated uncertainty requiring judgement => outcome REVIEW (whether the run is COMPLETE or INCOMPLETE).
4. Run INCOMPLETE (disconnect, timeout, missing mandatory applicable response, missing required evidence) with no validated findings => outcome null (not determined); route retry or human review per the approved disposition policy. Declining mandatory questions after identity is verified: outcome per approved rule (proposed: UNVERIFIABLE when refusal prevents essential verification, otherwise REVIEW) — owner decision (CP00-007).
5. PASS only when the run is COMPLETE, all approved gates passed, all applicable mandatory responses are validated satisfactory, required evidence is COMPLETE and there are no validated concerns or red flags; pilot requires human closure.
6. Case effective outcome across attempts: ESCALATE if any unresolved validated RED_FLAG on any attempt; else REVIEW if any unresolved validated CONCERN; else the most recent non-null attempt outcome; else null. Findings are resolved only by human review decisions.
7. Prototype suspected mis-selling rule (any validated RED_FLAG on a mis-selling-indicator question, or >=2 validated CONCERNs on such questions) proposed for approval; suspected only, never confirmed by automation.

Capture typed responses, original wording/evidence, answer status, validated/candidate flag, reason, rule version and revision. Clarify unclear audio; bounded re-question; do not invent or lead answers. For premium recall, amount expected is backend-only; optional approved explanation after attempting/recording recall. For OTP/Singpass questions, ask whether shared, never solicit secret values. Wrong person/decline/unsupported language follow safe disposition. Avoid false assurance of legitimacy: offer independently verified official contact method approved by company, not unverified promises. Legal claims, free-look wording and any remedial advice must come from approved versioned content; not LLM invention.

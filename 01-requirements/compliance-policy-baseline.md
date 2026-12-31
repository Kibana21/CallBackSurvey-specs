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

Keep existing synthetic names/test facts and original question bank descriptions only as reference; build approved question IDs, rubric and versioned branch logic in CP-03. No implied access to original JSON question bank/code beyond provided spec. Support combined module logic based on product/sales channel/explicit selected-client and replacement inputs; risk/profile classification governed by business rules, not model speculation.

## Proposed rule priority
Run status distinct from business outcome; findings and original evidence preserved even when a later call ends early. Review outcome priority is an initial proposal for owner approval.
1. Identity/disclosure/process not verified or customer refuses essential verification => UNVERIFIABLE (or INCOMPLETE if simply disconnected before assessment), no policy disclosure and human/contact policy path. Retain earlier candidate findings with evidence and explicit validation status; do not score unverified person as true finding.
2. Valid, evidence-linked RED_FLAG on a verified customer's applicable question => ESCALATE even if later disconnects; run may remain INCOMPLETE; route human. No assertion of confirmed mis-selling.
3. Missing mandatory applicable response, missing required recording/evidence, timeout/disconnection with no eligible red flag => INCOMPLETE or UNVERIFIABLE according to gate; route review/retry per approved policy.
4. Valid concern or uncertainty => REVIEW. Optional unanswered may be allowed only if configured and does not weaken mandatory gate.
5. Only when all approved gates, applicable mandatory validated satisfactory data, completed run and required evidence succeed, with no concerns/red flags => PASS candidate; default pilot requires human closure.
6. Prototype suspected mis-selling rule (any valid RED_FLAG on mis-selling question or >=2 concerns on such questions) proposed for approval; not a confirmed finding. Human decision distinct from automatic classification.

Capture typed responses, original wording/evidence, answer status, validated/candidate flag, reason, rule version and revision. Clarify unclear audio; bounded re-question; do not invent or lead answers. For premium recall, amount expected is backend-only; optional approved explanation after attempting/recording recall. For OTP/Singpass questions, ask whether shared, never solicit secret values. Wrong person/decline/unsupported language follow safe disposition. Avoid false assurance of legitimacy: offer independently verified official contact method approved by company, not unverified promises. Legal claims, free-look wording and any remedial advice must come from approved versioned content; not LLM invention.

> **SUPERSEDED — HISTORICAL REFERENCE ONLY (v0.2.0-proposed, 31 Dec 2026).**
> This root-level copy of the prototype requirements is **not** a current requirement and does not serve as the production baseline. The authoritative baseline is the specification pack starting at [README.md](README.md). The preserved reference copy is `99-references/prototype/google-live-requirements.md`; prototype → baseline mapping is in `08-delivery/reviews/prototype-delta.md`. Implementation agents must not treat this file as requirements (AGENTS.md).

# Requirements: AI Call-back Verification Voice Bot (GoogleLive prototype)

Source: reverse-engineered from `GoogleLive/` (code, call scripts, question bank, saved calls from 24 Nov 2026).
Status: working single-machine prototype. `CallBackSurvey-backend`, `-frontend` and `-specs` are empty repos, so this document also serves as the baseline spec for the production build.

---

## 1. Purpose

After an insurance policy is sold in Singapore, the insurer has to call the customer back and confirm the sale was fair. The rules behind this are MAS Fair Dealing guidelines and the Balanced Scorecard framework. These call-backs are done by people today.

The system replaces the human caller with a voice AI agent that:

1. Calls the customer as **"Mei Ling"**, an officer of AIA Singapore's independent **Customer Verification Unit** (not the selling agent).
2. Asks a set of compliance questions chosen for the product and the sales channel.
3. Grades each answer as **ok / concern / red flag** while the call is running.
4. Gives the call an outcome of **PASS / REVIEW / ESCALATE**, plus a **mis-selling suspected** yes or no.
5. Saves the recording, the transcript and a structured result for the compliance team.

## 2. Scope

### 2.1 In the prototype
- A browser-based "call": the tester plays the client through their own microphone. There is no phone line.
- Six demo call scripts with hard-coded client and policy profiles.
- Live checklist, outcome display, call recording and replay.
- Results saved as JSON files on local disk.

### 2.2 Not in the prototype (needed for production, see §10)
- Outbound telephony (PSTN/SIP dialling, retries, voicemail, no-answer handling).
- Integration with the policy admin system or CRM to load real client, policy and agent data.
- A case-management workflow for REVIEW and ESCALATE outcomes (assigning, follow-up, closure).
- Authentication, role-based access, audit trail, encryption, data retention.
- A database, multiple users, concurrency, scaling.

## 3. Users

| Role | In the prototype | Needs |
|---|---|---|
| Customer (policyholder) | Played by a tester in the browser | A short, polite call in their own language |
| Compliance / CVU officer | Uses the web console | Watch calls live, review outcomes, replay recordings, follow up on flags |
| Script author (compliance) | Edits JSON files | Build call scripts from reusable question blocks without changing code |
| Demo presenter | Uses the web console | Role-play hints per scenario so the mis-selling detection can be shown |

## 4. Solution overview

```
Browser (static/)                         FastAPI server (server.py)              Google Vertex AI
------------------                        --------------------------              ----------------
mic -> AudioWorklet 16 kHz PCM16  --WS-->  /ws?survey=<id>  --LiveRequestQueue-->  Gemini Live native audio
speaker <- AudioWorklet 24 kHz    <--WS--  ADK Runner.run_live (BIDI)  <--------   (gemini-live-2.5-flash-
transcript / checklist <- JSON events      tools: record_answer, finish_survey      native-audio, us-central1)
MediaRecorder (mixed both voices) --POST-> /api/calls/{id}/audio
                                           files: calls/<id>/meta.json, audio.webm, responses/*.json
```

- **Agent framework:** Google ADK (`google-adk>=2.15`), one `Agent` built for each call, with the script injected into its system instruction.
- **Model:** `gemini-live-2.5-flash-native-audio` on Vertex AI, using a service-account key from `api_key.json`.
- **Voice:** prebuilt voice `Aoede` (female). The Singaporean accent comes from the persona prompt.
- **Server:** FastAPI + uvicorn. It serves the UI, the REST API and one websocket per call.

## 5. Functional requirements

### 5.1 Call scripts and question bank

| ID | Requirement |
|---|---|
| FR-S1 | Questions live in reusable **blocks** (`surveys/blocks.json`). Each block has a name and an ordered list of questions. |
| FR-S2 | Each question has: `id` (unique), `text` (what to ask), `check` (what an ok answer looks like), `red_flag_if` (what counts as a red flag), and an optional `missell: true` that marks it as a mis-selling indicator. |
| FR-S3 | Question text can contain profile placeholders such as `{client_name}`, `{dob}`, `{policy_name}`, `{agent_name}`, `{premium}`, `{frequency}`, `{term}`, `{purchase_date}` and `{insurer}`. They are filled from the script profile. A missing value shows as `[unknown]`. |
| FR-S4 | A **call script** (`surveys/scripts/*.json`) defines `id`, `title`, `product`, `channel`, `tags`, `focus` (what the call must find out), `profile` (client and policy on file), `roleplay_tips` (demo only) and `sections`. A section is either a block name or an inline block. |
| FR-S5 | Scripts are composed: identity, then the channel block, then the FNA block, then the product block, then commitments, conduct, free-look and closing. Section order is the order the questions are asked. |
| FR-S6 | Scripts are loaded from disk on each request, so a new or edited script needs no code change or restart. If an id is unknown, `ilp_f2f_missell` is used. |

**Question blocks (16 blocks, about 50 questions):**

| Block | Purpose | Mis-selling indicators |
|---|---|---|
| identity | Name/DOB match; applied voluntarily through the named agent | – |
| fna | Fact-find done, FNA copy received and accurate, existing cover reviewed | all 3 |
| commitments | Knows it is insurance, not a deposit; recalls the premium unprompted; can afford it | affordability |
| conduct | Features and risks explained, no pressure; no rebates, gifts or vouchers | – |
| free_look | Knows about the 14-day free-look cancellation period (explained if not) | – |
| closing | Any remaining concerns or regret | – |
| channel_f2f | Meeting place, time to consider, PS/BI walkthrough | 2 |
| channel_nftf | Video/phone/online mode, NRIC shown on camera, documents shared on screen, signed on own device, **Singpass/OTP never shared** | 1 |
| channel_roadshow | Location, approached in passing or given time, rep identified as insurance rep | 1 |
| channel_bank | Original reason for the branch visit (fixed-deposit diversion), insurer vs bank / SDIC | 1 |
| channel_replacement | Downsides of switching explained, written comparison given, replacement form signed (twisting) | 2 |
| product_ilp | Risk profiling, fund suitability, not guaranteed, projected 4%/8% returns, fees, horizon, emergency fund | 5 |
| product_par | Guaranteed vs non-guaranteed, bonus risk, early-surrender loss | 2 |
| product_ip | Existing MediShield/corporate cover (duplicate risk), deductible/co-insurance, premiums rise with age band, MediSave vs cash | 1 |
| selected_client | Trusted Individual present, language used, **cold comprehension test**, supervisor call | 1 |

### 5.2 Demo scenarios (six scripts)

| Script id | Product · Channel | Client (demo) | Questions | What it tests |
|---|---|---|---|---|
| ilp_f2f_missell | ILP · face-to-face | Tan Wei Ming, 35, $800/mo × 25y | 22 | No real fact-find, "8% confirm can get", short horizon, no emergency buffer |
| ilp_nftf_digital | ILP · video/digital | Priya Nair, 41, $12k/yr × 15y | 22 | Sale done over WhatsApp, OTP shared, BI only emailed afterwards |
| ilp_selected_client | ILP · home visit | Lim Ah Kow, 66, $50k single premium, Mandarin speaker | 20 | Vulnerable client: no Trusted Individual, English-only explanation, thinks it is a deposit |
| ip_roadshow | Integrated Shield · mall roadshow | Nur Aisyah, 29, $680/yr | 19 | "Lucky draw survey" approach, duplicate Shield, thinks MediSave pays everything |
| par_bancassurance | Endowment · bank branch | Siti Rahmah, 52, $20k/yr × 5y | 17 | Diverted from a fixed-deposit renewal, thinks the bank guarantees it |
| wholelife_replacement | Whole Life · replacement | Daniel Wong, 45, $4.2k/yr × 20y | 18 | Twisting: "no loss" switch, no comparison, no replacement form |

### 5.3 Voice agent behaviour (persona and conversation rules)

| ID | Requirement |
|---|---|
| FR-A1 | **Persona:** Mei Ling, a Singaporean woman in her early 30s from the independent CVU. She is warm and polite, with a light local touch ("okay", "alright ah", "can") and no heavy Singlish. She uses short spoken sentences, with no lists, markdown or emoji. |
| FR-A2 | **Opening:** greet the client by name, introduce herself and the CVU, say what the call is about (the named policy, a few minutes, for the client's protection), say **the call is recorded**, and ask whether now is a good time. |
| FR-A3 | **Language:** mirror the client. Switch the whole call to Mandarin, Malay or Tamil if the client uses it, and switch back if they do. Offer another language if the client struggles with English. **Recorded answers and summaries are always written in English.** |
| FR-A4 | Ask **one question at a time**, in natural wording, in section order. She may merge or reorder slightly when the client has already covered a question. She never reads out the check or red-flag notes. |
| FR-A5 | **Recall and comprehension questions** (premium, `sc_comprehension`) are asked open-ended. She does not give the answer or describe the product before the client tries. She explains afterwards. |
| FR-A6 | She gives a short, varied acknowledgement after each answer. For a vague or worrying answer she asks **one** gentle follow-up. She stays neutral and never accuses the selling agent. |
| FR-A7 | **Remedial explanation:** if the client does not know about free-look or misunderstands something important, she explains it simply before moving on. |
| FR-A8 | If the client declines a question, the answer is recorded as `"declined"` with flag `concern`. |
| FR-A9 | **No repetition:** she never repeats her introduction or the question just asked. When the client gives only filler ("okay", "hello?", noise), she waits or says "take your time". |
| FR-A10 | **Closing:** once everything is answered she thanks the client. If there were concerns she says a colleague will follow up, without promising a refund. Then she says goodbye and calls `finish_survey`. |
| FR-A11 | She never mentions tools, flags or scoring to the client. |

### 5.4 Answer capture (tool `record_answer`)

| ID | Requirement |
|---|---|
| FR-T1 | Signature: `record_answer(question_id, answer, flag, note)`. `answer` is a short faithful summary; `flag` is one of `ok`, `concern` or `red_flag`; `note` is one sentence explaining the flag. |
| FR-T2 | The tool is called **silently, before the agent speaks again**: first record, then one short turn with an acknowledgement and the next question. |
| FR-T3 | An unknown `question_id` returns an error that lists the valid ids. An invalid flag is turned into `concern`. |
| FR-T4 | Calling again for the same question overwrites the answer, so the client can correct themselves. An identical repeat call returns `already_recorded` and tells the model to move on. |
| FR-T5 | The tool returns `next_question_id`, `remaining_count` and `all_done`, which drive the order of the call. |
| FR-T6 | Each recorded answer is streamed to the UI straight away, so the checklist updates live. |

### 5.5 Outcome scoring (tool `finish_survey`)

| ID | Requirement |
|---|---|
| FR-O1 | Signature: `finish_survey(summary, missell_assessment)`. The LLM writes a 2–3 sentence summary and its own reasoning on whether the policy was mis-sold. |
| FR-O2 | **The outcome is decided by rules, not by the LLM:**<br>• any `red_flag` → **ESCALATE**<br>• else any `concern` or any unanswered question → **REVIEW**<br>• else → **PASS** |
| FR-O3 | **Mis-selling suspected** = at least one red flag on a `missell` question, **or** at least two concerns on `missell` questions. `missell_indicators` lists those question ids. |
| FR-O4 | The result holds the script id and title, the client profile, session id, timestamp, outcome, missell_suspected, missell_indicators, red_flags, concerns, unanswered, agent_summary, missell_assessment and every answer with its `recorded_at` time. It is written to `responses/<script>_<ts>_<session8>.json`. |
| FR-O5 | **Idempotent:** a second call within the same session returns the saved result with `already_saved` and writes nothing. |

### 5.6 Call lifecycle

| ID | Requirement |
|---|---|
| FR-L1 | **Warm line:** selecting a script opens the websocket and the Gemini Live session in advance, so **Start** connects at once. A warm line that is not started within `WARM_LINE_SECONDS` (300 s) is closed and quietly reopened. |
| FR-L2 | **Start:** creates `call_id = <UTC yyyymmdd_HHMMSS>_<script>_<session6>`, makes `calls/<call_id>/`, and sends a kickoff turn ("client has picked up: begin the call"). Mei Ling then speaks first. |
| FR-L3 | Mic audio is forwarded only after Start. Before Start it is dropped. |
| FR-L4 | **Barge-in:** when the client interrupts, the server sends `interrupted` and the browser flushes queued bot audio. |
| FR-L5 | **Voice activity detection:** low start-of-speech sensitivity, 200 ms prefix padding, 700 ms silence before a turn ends. This stops noise from cutting Mei Ling off and stops short pauses from ending the client's turn. |
| FR-L6 | **Echo gate (browser):** while bot audio is playing (+200 ms), mic frames with RMS below 0.02 are replaced with silence. Louder speech still passes, so barge-in works. The browser also enables echo cancellation, noise suppression and auto gain. |
| FR-L7 | **Hard cap:** a call is ended after `MAX_SESSION_SECONDS` (900 s) to limit cost. |
| FR-L8 | **End:** by the user (End call), by the browser disconnecting or by the time cap. `meta.json` is always written when the call closes, even if `finish_survey` never ran. Such a call shows as **INCOMPLETE**. |
| FR-L9 | After a call ends, a new warm line is opened for the next call. |

### 5.7 Recording, transcript and storage

| ID | Requirement |
|---|---|
| FR-R1 | Both input and output audio are transcribed live. Partial text is streamed to the UI. Final utterances go into the transcript with a time offset from call start and the speaker (`agent` or `client`). |
| FR-R2 | The browser records **one mixed track** (bot plus mic) with MediaRecorder (webm/opus, 1 s chunks) and uploads it to `POST /api/calls/{id}/audio` when the call ends. Limit 200 MB; call id checked against `^[A-Za-z0-9_-]{8,80}$`. |
| FR-R3 | `calls/<id>/meta.json` holds call_id, script id and title, client name, profile, start and end time, duration_s, transcript[], answers[] (raw tool-call args, in order) and result{}. |
| FR-R4 | `responses/` holds the final compliance result for each completed call (§5.5). |

### 5.8 Operations console (web UI)

| ID | Requirement |
|---|---|
| FR-U1 | Three-column layout with AIA branding. It works down to phone width. |
| FR-U2 | **Left:** list of call scripts (title, client, channel, tags) and **Recorded calls**, newest first, each with client, script, date and time, duration, audio icon and an outcome chip (PASS/REVIEW/ESCALATE/INCOMPLETE). Both lists are disabled during a call. |
| FR-U3 | **Centre top:** client profile card with name, age, product, insurer, a SELECTED CLIENT badge where it applies, policy facts (premium, term, agent, channel, purchase date, application no., DOB, language, policy being replaced), the call objective, and role-play ideas. |
| FR-U4 | **Centre:** call bar with Mei Ling avatar (pulses while speaking), REC indicator, timer and Start/End button. Live transcript as chat bubbles. In replay mode there is an audio player, or a "transcript only" note. |
| FR-U5 | **Right:** compliance checklist by section. Mis-selling questions carry a tag. The current question is highlighted and the dot colour shows the flag. Each answer and note sits under its question. There is a progress bar, ok/concern/red-flag counts, and an outcome banner showing outcome, mis-selling status and the saved file name. |
| FR-U6 | Opening a recorded call restores its profile, checklist, outcome, timestamped transcript and audio. |

### 5.9 API

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Console UI |
| GET | `/api/surveys` | Scripts with resolved sections and questions (no check or red-flag text) |
| GET | `/api/calls` | Recorded calls summary, newest first |
| GET | `/api/calls/{id}` | Full meta for one call plus audio_url |
| POST | `/api/calls/{id}/audio` | Upload the mixed recording |
| GET | `/calls/{id}/audio.webm` | Static recording file |
| WS | `/ws?survey=<id>` | One line = one call. Client sends binary 16 kHz PCM16 frames and `{"type":"start"}` / `{"type":"stop"}`. Server sends binary 24 kHz PCM16 audio plus JSON events: `ready`, `session`, `user`, `bot` (with `final`), `interrupted`, `turn_complete`, `answer`, `done`, `error`. |

## 6. Data model (summary)

- **Script**: id, title, product, channel, tags[], focus, profile{client_name, dob, age, policy_name, insurer, application_no, agent_name, premium, frequency, term, purchase_date, selected_client, language?, replacing?}, roleplay_tips[], sections[]
- **Question**: id, text, check, red_flag_if, missell?
- **Answer**: question_id, answer, flag (ok|concern|red_flag), note, recorded_at
- **Result**: outcome (PASS|REVIEW|ESCALATE), missell_suspected, missell_indicators[], red_flags[], concerns[], unanswered[], agent_summary, missell_assessment, answers{}
- **Call meta**: call_id, timings, transcript[{t, speaker, text}], answers[], result

## 7. Non-functional requirements (as built)

| Area | Requirement / current setting |
|---|---|
| Latency | The warm line keeps the time to the first spoken word close to zero. Audio is streamed in 100 ms frames. |
| Cost | 15-min cap per call; idle warm lines closed after 5 min. |
| Config | Env vars: `GEMINI_LIVE_MODEL`, `GEMINI_LIVE_LOCATION` (must be a region; live models are not served on `global`), `GEMINI_VOICE`, `MAX_SESSION_SECONDS`, `WARM_LINE_SECONDS`. |
| Runtime | Python 3.12+, Chrome with a microphone, served over `localhost` (secure context for the mic). Needs `SSL_CERT_FILE=$(python -m certifi)` on macOS python.org builds. |
| Cloud | GCP service account with the Vertex AI User role; Vertex AI API enabled. |
| Auditability | Every answer is time-stamped; the full transcript and audio are kept; the outcome rule is deterministic and explainable. |

## 8. Evidence from saved test calls (24 Nov 2026)

| Call | Result | What it shows |
|---|---|---|
| ilp_selected_client (Lim Ah Kow, 3m43s) | ESCALATE, mis-selling suspected | Full flow worked: no FNA copy, existing cover not checked, didn't know the funds or fees, premium recalled as $100k against an actual $50k, "a bit of a stretch". |
| wholelife_replacement (Daniel Wong) | REVIEW, mis-selling suspected | The client declined everything after the ID check. **8 identical result files were written in 9 s**, which shows the model calling `finish_survey` again and again (the idempotency guard in FR-O5 now exists to stop this). |
| survey_…a5f86ba5 | – | Left over from an earlier `customer_satisfaction_v1` schema. |

## 9. Gaps and risks found in the prototype

1. **Identity is not really verified.** In the Lim Ah Kow call, `id_confirm` and `voluntary_application` were both marked `ok` with the answer "Client agreed to proceed with the call". The DOB was never asked. The LLM decides the flag, so a required check can be skipped quietly. Production needs deterministic gates for identity, consent and the Singpass/OTP check.
2. **A noisy transcript is treated as an answer.** The client's reply "knob" (transcription noise) was recorded as an answer to `sc_supervisor_call`. The agent should confirm low-confidence answers before recording them.
3. **Declining everything scores only REVIEW.** A client who refuses every question gets the same outcome as one minor concern. A rule is needed for "uncooperative / unverifiable" (for example, escalate or schedule a human call-back).
4. **Mis-selling detection depends on how the LLM flags answers.** The rule (FR-O3) is fixed, but its inputs come from the model. A test set of role-play calls is needed to measure how consistent the flags are.
5. **`answers[]` in meta.json is a raw log of tool-call arguments.** It can contain duplicates and corrected answers, while `result.answers` holds the final values. Downstream users should read `result`.
6. **The recording upload depends on the browser.** If the tab closes, the audio is lost. Telephony recording has to happen on the server side.
7. **Security:** no authentication; `/calls` is served to anyone who can reach the server; PII is stored in plain-text JSON; `api_key.json` (a service-account private key) sits in the project folder and must never be committed. Use Secret Manager or workload identity instead.
8. **Single process, in-memory sessions.** A restart loses any live call's state. One server cannot scale.
9. **Data residency:** the model runs in `us-central1`. Customer PII and voice from Singapore leave the country, which needs MAS TRM and PDPA review (or a Singapore or nearby region if live models become available there).
10. The README still points to the old path `AI/kb_brain/GoogleLive`.
11. **UI bug, recorded-call replay:** `renderScripts()` (`static/main.js:38`) attaches `selectScript` to every `.script` element, and the recorded-call buttons are also `.script`. Once any script has been selected, clicking a recorded call opens the first script (Tan Wei Ming) instead of the replay. Fix: use the selector `#scripts .script`.

Screenshots of the console: `screenshots/` (see `screenshots/README.md`).

## 10. Production requirements (to build in the CallBackSurvey backend, frontend and specs repos)

| # | Requirement |
|---|---|
| P1 | **Telephony:** outbound dialling through a SIP/PSTN provider bridged to Gemini Live. Handle call windows, retries, no-answer, voicemail, wrong person and "call me later" rescheduling. |
| P2 | **Case intake:** pull new policies (client, policy, agent, channel, Selected Client status, preferred language, replacement flag) from the policy admin system. Choose the script automatically from product × channel × client type. |
| P3 | **Script management:** a compliance-owned editor with versioning and approval for blocks and scripts. Each result records the script version used. |
| P4 | **Deterministic controls:** fixed identity verification (name plus DOB match) before any policy detail is discussed. Required questions cannot be skipped. Rule-based escalation for hard red flags (OTP sharing, inducements, "guaranteed returns"). |
| P5 | **Case workflow:** a REVIEW or ESCALATE outcome opens a case for a human CVU officer (queue, SLA, notes, closure reason). A mis-selling finding is linked to the selling agent for Balanced Scorecard reporting. |
| P6 | **Reporting:** outcomes by product, channel and agent; mis-selling indicator rates; completion and decline rates; average call length and cost. |
| P7 | **Security and compliance:** SSO and RBAC; encrypted storage (database plus object storage for audio); an audit log of who listened to or changed what; retention and deletion policy; PII masking in logs; consent and recording disclosure kept. |
| P8 | **Quality assurance:** a regression set of role-play calls per scenario (including the role-play tips) with expected flags. Monitor flag accuracy, wrong language switches and skipped questions. A human reviews a sample of PASS calls. |
| P9 | **Scale and reliability:** stateless call workers, persistent session state, concurrent calls, and recovery when a session drops (Gemini Live sessions have a time limit). |

## 11. Open questions

1. Is the target insurer AIA Singapore only, or is the bot meant to serve several insurers (`insurer` is already a profile field)?
2. Which telephony provider, and does the call-back have to come from a recognised AIA number?
3. Is a fully automated PASS acceptable to MAS and internal audit, or does every call need a human sign-off?
4. Is the deliberate "Singaporean accent" acceptable when the voice is synthetic? Must the bot say up front that it is an AI?
5. Is Gemini Live in us-central1 acceptable for data residency, and is a fallback model or provider needed?
6. Should Malay and Tamil be tested and supported formally, as Mandarin is?

# SPIKE-01 — cost estimate and proposed spending-cap worksheet

Revision 0.1.0, 2 Jan 2027. Prepared under the owner's instruction of 2 Jan 2027 (§12). **An estimate for approval. No provider cost was incurred, no provider was called and no credential was accessed in preparing it.** Companion to the [focused proposal 0.4.0](SPIKE-01-focused-proposal.md), the [scenario matrix](SPIKE-01-scenario-matrix.md) and the [harness design](SPIKE-01-harness-design.md).

## 1. Result in one table
USD, for the recommended model candidate (§2). "Planning" is what the experiment is expected to cost; "conservative bound" is a deliberately pessimistic ceiling used to size the cap. Neither is a measurement.

| Phase | Sessions | Planning estimate | Conservative bound | **Recommended spending cap** |
|---|---|---|---|---|
| Phase 1 (initial) | 42 measured + up to 8 reserve (3 preflight, 5 repeats) = **at most 50** | about **USD 47** | about **USD 355** | **USD 350** |
| Phase 2 (optional repetitions; **not executed without a separate approval**) | 36 measured + up to 6 repeats = at most 42 more | about USD 36 more | about USD 290 more | **USD 300 more** |
| Both phases | 78 measured; at most 92 session starts | about **USD 83** | about **USD 646** | **USD 650 in total** |

**Recommendation for approval:** a hard cap of **USD 350 for Phase 1**. Phase 2 is proposed only after Phase 1 is reported, with its own cap sized from the measured Phase 1 cost (which should make it far smaller than USD 300). People cost (engineering within the five-day timebox, any testers and listeners) is separate and is not in these figures.

## 2. Prices used, their source and their date
Read on **2 Jan 2027** from the provider's public documentation. **The pages showed no "last updated" date.** Some pages could be read only in part (see §7), so **every figure below must be re-read on the day the spike is approved and recorded in the spike report with that date.** Prices are per 1 million tokens, standard pay-as-you-go.

| Candidate (Vertex AI model ID) | Status as published | Text in | Audio in | Text out | Audio out |
|---|---|---|---|---|---|
| **`gemini-3.8-live`** (page name "Gemini 3.8 Live API") | Generally available; marked recommended | $0.75 | $3.00 | $4.50 | $12.00 |
| `gemini-live-2.5-flash-native-audio` (page name "Gemini 2.5 Flash Live API") | Generally available | $0.50 | $3.00 | $2.00 | $12.00 |

Sources: Vertex AI generative AI pricing page (`cloud.google.com/vertex-ai/generative-ai/pricing`); Vertex AI Live API overview and model pages (`docs.cloud.google.com/vertex-ai/generative-ai/docs/live-api`). The Gemini Developer API price list shows the same token prices for its 3.8 Live model and adds per-minute equivalents ($0.005 per minute audio in, $0.018 per minute audio out), read from a partly truncated page.

Other published facts the estimate depends on:

| Fact | As published | Note |
|---|---|---|
| Audio tokenisation | "25 tokens per second of audio" (Live pages) | A general tokens page says 32 per second; the pages disagree. 25 is used; the harness measures it |
| **How a Live session is billed** | Tokens are "calculated per turn"; the context window "includes new tokens for the current turn plus all accumulated tokens from previous turns"; "tokens from past turns are re-processed and billed in every new turn" | **This is why billed input is a multiple of what the backend delivers.** It is the largest driver of cost |
| Context window | 128k tokens for Live models (Vertex) | The Developer API pages give 32k for some models; to confirm for the chosen model |
| Audio-only session length | 15 minutes without context compression | Equal to the platform's 900 s conversation cap |
| Connection lifetime | "around 10 minutes", with a warning message 60 seconds before the end | A session longer than this needs session resumption: relevant to the recovery and long-session scenarios |
| Token counting in advance | "Count Tokens API: Not supported" for `gemini-3.8-live` | So the budget check cannot ask the provider beforehand for this model; it relies on reported usage after each turn |
| Regions for `gemini-3.8-live` | Multi-region `us`, `eu`; `us-central1`; `asia-south1` | **Singapore (`asia-southeast1`) is not listed.** Regions for the 2.5 model were not stated on the pages read |
| Free tier | The Developer API lists a free tier for some Live models, whose use "may be used to improve products" | **Not proposed.** A paid, separately issued test project is assumed |

**Model, platform and region are not decided.** They are the owner's decision (OD-003). The estimate uses `gemini-3.8-live`; the 2.5 candidate changes the totals by less than 15% (planning) and under 1% (conservative).

## 3. Volumes used (from measured sizes; estimated tokens = characters ÷ 4)
From the proposal's delivered-context table (`M2-examples/sizes.md`, `M2-examples/running/`):

| Survey | Mode | Session start | Verification release | Per update × questions |
|---|---|---|---|---|
| Insurance `PSV_ILP_NFTF` | STEP_BY_STEP | 1,897 | 347 | 370 × 19 |
| | FULL_WORKFLOW | 5,678 | 4,766 | 160 × 19 |
| | HYBRID | 5,916 | 4,949 | 370 × 19 |
| Service follow-up `SFU_STANDARD` | STEP_BY_STEP | 1,876 | 326 | 420 × 8 |
| | FULL_WORKFLOW | 4,826 | 1,936 | 165 × 8 |
| | HYBRID | 5,056 | 2,097 | 420 × 8 |

Tool definitions: about 2,800 estimated tokens, once per session.

## 4. The calculation
Per session:

- text context at the end = (session start + tool definitions + verification release + updates) × estimate factor
- audio tokens accumulated = 25 per second × session seconds
- **billed input** = sum, over every model turn, of the context at that turn
- billed output = audio tokens spoken by the assistant + text output for tool calls
- cost = billed input × input price + billed output × output price

| Assumption | Planning | Conservative bound |
|---|---|---|
| Estimate factor (characters ÷ 4 against real provider tokens, plus provider tool-schema overhead) | 1.0 | 1.5 |
| Session length | Insurance 8 minutes; service follow-up 4 minutes | Every session runs to the 15-minute cap |
| Billed model turns | 2 per question + 6 | 3 per question + 10 |
| Context at each turn | Grows evenly from start to end (average of the two) | The final, largest context at every turn |
| Price applied to accumulated input | Text at the text rate; audio at the audio rate | **Everything at the audio-in rate ($3.00)** |
| Assistant speaks for | Half the session | Half the session |
| Text output per turn (tool calls) | 200 tokens | 200 tokens |

Cost per session, `gemini-3.8-live`:

| Survey | Mode | Planning | Conservative bound |
|---|---|---|---|
| Insurance | STEP_BY_STEP | $1.18 | $8.36 |
| | FULL_WORKFLOW | $1.31 | $9.63 |
| | HYBRID | $1.39 | $10.96 |
| Service follow-up | STEP_BY_STEP | $0.36 | $3.74 |
| | FULL_WORKFLOW | $0.41 | $4.13 |
| | HYBRID | $0.43 | $4.50 |

Totals:

| Item | Sessions | Planning | Conservative bound |
|---|---|---|---|
| Primary matrix (6 scenarios × 2 surveys × 3 modes × 1) | 36 | $30.47 | $247.84 |
| Forced recovery (one per mode, insurance; includes one rebuilt session start) and long session (one per mode, insurance, run to the cap) | 6 | $10.07 | $58.11 |
| **Initial measured sessions** | **42** | **$40.53** | **$305.94** |
| Preflight smoke test (one short service follow-up session per mode) | 3 | $1.20 | $12.36 |
| Contingency: repeats of sessions lost to a harness or provider fault, at the average session cost | up to 5 | $4.83 | $36.42 |
| **Phase 1 total** | **at most 50** | **$46.56** | **$354.73** |
| Phase 2: second repetition of the primary matrix | 36 | $30.47 | $247.84 |
| Phase 2 contingency repeats | up to 6 | $5.79 | $43.71 |
| **Both phases** | **at most 92** | **$82.81** | **$646.27** |

With `gemini-live-2.5-flash-native-audio`: Phase 1 planning $41.08, conservative $353.43; both phases $72.86 and $643.91.

What the estimate includes, as the owner listed: audio input; audio output; text input and output; tool definitions and results (tool results are the per-question updates); context growth (per-turn re-billing of the accumulated context); failed or repeated sessions (the reserve); a conservative contingency (the conservative bound itself, and the reserve).

## 5. Why the two columns differ so much, and which to trust
Nobody has measured a session yet. The planning column assumes a conversation of ordinary length billed as published. The conservative column stacks every pessimistic assumption at once: every session at the time limit, the largest context re-billed at every turn, three model turns per question, and all of it at the audio price. **The truth is expected nearer the planning column**; the cap is sized from the conservative column so that the experiment can finish even if the pessimistic assumptions hold. The first three preflight sessions give the first real figures, and the harness re-projects the total from them before the matrix starts (harness design §9).

## 6. How the experiment stays inside the cap
The provider reports billing with a delay, so the harness never relies on the bill. It keeps its own running cost from the token usage each session reports, priced at the table in §2, and applies these limits (harness design §9):

| Limit | Value proposed | Action |
|---|---|---|
| Per-session cost ceiling | USD 12 (above the highest conservative session, $10.96) | End that session; classify as "unexpected cost growth" |
| Per-session time ceiling | 900 seconds (the existing conversation cap); 960 seconds wall clock as a hard stop | End that session |
| Campaign soft stop | **70% of the approved cap** by the harness's own count (USD 245 of USD 350) | No new session is started; report what was completed. The 30% margin covers delayed or under-counted usage |
| Campaign hard stop | The approved cap | Nothing runs; the owner is asked |
| Session-count ceiling | 50 session starts in Phase 1 | No new session is started |
| Usage not reported | If a session ends without usage figures, it is priced at the conservative bound for its survey and mode | Keeps the running total pessimistic |
| Re-projection | After the preflight, and after every 12 sessions: projected total = spent + remaining × observed average × 1.5 | If the projection exceeds the soft stop, the harness stops and asks |

A billing budget with alerts on a dedicated test project is recommended as an independent backstop. It is an alert, not a stop: cloud budgets do not by themselves prevent spending, and their data is also delayed.

## 7. What is not known, and what I need from you
| Unknown | Effect | Needed |
|---|---|---|
| The exact model, platform (Vertex AI or the Gemini Developer API) and region | Prices and limits differ by model; region affects data location and availability | Your decision (OD-003). Checklist items 3 and 4 |
| Whether the published prices are current on the approval day | The pages carry no date; two pages were read only in part | Re-read and record on the approval day |
| Whether accumulated audio in the context is re-billed at the audio or the text rate | Up to a fourfold difference on the largest cost line | Measured by the preflight |
| The real ratio of provider tokens to characters ÷ 4 | Scales every text figure | Measured by the spike (its purpose under Q12) |
| Whether global or non-global endpoint pricing applies | Only non-global rows were read for the 3.8 model | Confirm with the chosen region |
| Taxes, currency conversion, any minimum charges or support plan of the billing account | Not in the estimate | Your billing arrangement |

No provider price was invented: every price in §2 is quoted from a page read on the date given, and anything that could not be read is listed here as unknown.

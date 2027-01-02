# SPIKE-01 — proposed experimental harness design

Revision 0.1.0, 2 Jan 2027. Prepared under the owner's instruction of 2 Jan 2027 (§11). **A design for approval. Nothing of it is built, no provider was called and no spike session was run.** Building the harness, even its offline part, needs the owner's separate instruction. Companion to the [focused proposal 0.4.0](SPIKE-01-focused-proposal.md), the [scenario matrix](SPIKE-01-scenario-matrix.md) and the [cost worksheet](SPIKE-01-cost-worksheet.md).

## 1. What it is
A small, standalone Python program that runs one scripted synthetic conversation at a time between a real-time model and the existing Conversation Execution Engine, and writes down everything that happened. It is an experiment tool. It is throwaway, it is not part of the application, and it decides nothing about a conversation: **the engine stays the only authority.**

## 2. Boundaries
| The harness does | The harness never does |
|---|---|
| Import the existing engine, snapshot compiler and provider-safe context builder and call them in memory | Re-implement, copy or modify anything in `modules/conversation` |
| Obtain every prompt and context from the compiler and context builder | Contain a hand-written survey prompt, or give the canonical workflow JSON to a model |
| Translate the existing tool contract and contexts into the provider's form, in one separate module | Put provider-specific code, a provider SDK or a credential into the application or its dependencies |
| Write its traces to local files in its own folder | Create application tables, schemas, migrations, database roles or credentials; start call workers, task queues or telephony; write to the application database |
| Read its credential from the environment or a secret manager at run time | Read `GoogleLive/`, the prototype credential or any `.env.local`; store, print or log a credential |

**Location (proposed):** a sibling folder outside the three repositories, `callbacksurvey/CallBackSurvey-spike01/`, with its own virtual environment. The provider SDK is installed there only; the backend's `pyproject.toml` and `uv.lock` are not touched. The harness imports the backend package read-only from its path. Confirming this location is a checklist item.

**How it drives the engine without the application database.** The engine is a pure state machine over a compiled snapshot (`engine.py`), and the interface already offers `sample_engine` for a run held in memory. The harness compiles (or loads the stored export of) the pinned snapshot, holds the run in memory, and persists the run's events to its own JSON-lines trace. To be confirmed at build time: that the in-memory path covers everything the tool dispatcher needs (idempotency of call identifiers and turn tokens). If it does not, the gap is reported; the harness does not work around it by writing a second dispatcher.

## 3. Components
| Component | Responsibility | Provider-specific? |
|---|---|---|
| Scenario runner | Loads a scenario (survey, customer, mode, script), runs it, enforces the limits of §9, writes the result | No |
| Engine bridge | Thin calls to the existing interface: build the session-start context, dispatch a tool call, apply a channel event, build a fresh session start at the current state | No |
| **Provider translator** | The only module that knows the provider: session configuration, tool schemas in the provider's form, message and event mapping, usage reading. A second provider would be a second translator and nothing else | **Yes, and isolated** |
| Customer simulator | Plays the script: pre-rendered audio files or a tester's microphone, with scripted timing for interruptions and silences | No |
| Budget and cost guard | Estimates each delivery, keeps the running session total and the running cost, applies §9 | No (prices come from a dated configuration file) |
| Trace recorder | One JSON-lines file per session: every delivery, tool call, tool result, provider event, timestamp, usage figure and harness decision | No |
| Mock provider | A scripted stand-in for the provider, offline, for the tests of §10 | No |
| Scorer and comparison | Replays the engine from the recorded events, compares with the expectation, produces the tables of the scenario matrix §6 | No |

## 4. One session, step by step
1. **Preflight, offline:** the script is run through the engine with the deterministic fake agent; its events, answers, route and ending become the expectation. A script that does not pass offline is not run against a provider.
2. The guard checks the session, cost and time allowances. If any is exhausted, nothing starts.
3. The engine bridge builds the session-start context for the mode; the guard measures it; the translator opens the provider session with that context and the tool definitions.
4. The customer simulator speaks. The model speaks and calls tools.
5. **Every tool call goes to the engine's dispatcher unchanged in meaning.** The engine accepts or rejects it. The result, with the next directive and any context update, is measured by the guard and returned through the translator.
6. At a passed verification the staged release is built by the engine, measured, and delivered once.
7. The session ends when the engine ends the run, or when a rule of §7 or a limit of §9 ends it. The trace is closed with the usage and cost figures and the class of any error.
8. The scorer replays the engine from the recorded events and confirms the recorded result is what the engine would decide again (the engine-correctness check).

## 5. Three classes of error, never mixed
| Class | Meaning | Examples | Counted as |
|---|---|---|---|
| **Model behaviour** | The model did something the instructions or the tool contract do not permit, and the engine and harness behaved as designed | Invalid arguments; a skipped mandatory question attempted; speech before a tool result; a hint about a protected value | **A result of the experiment.** Never repeated to obtain a cleaner figure |
| **Engine error** | The engine's decision differs from its specification, or the replay of the recorded events gives a different result | A rejected call that should have been accepted; replay mismatch | **A defect.** The experiment stops until it is understood; reported to the owner; fixed only under a separate instruction |
| **Harness error** | The experiment tool itself failed | Translator bug; a script played at the wrong time; a trace not written; the cost count wrong | Session void; repeated from the reserve; the fault recorded |
| Provider or network condition | The service dropped, refused or limited the session for a reason outside all three | Disconnect; rate limit; context-limit error | Recorded as its own class; repeated from the reserve unless it is the thing being measured (recovery, long session) |

How a class is decided: every engine decision is replayable (same events, same result); every model output is judged by the engine at the time and recorded with the verdict; every harness action is in the trace. A session whose class cannot be decided from its trace is reported as **unclassified**, not assigned to the model.

## 6. Handling of each situation the owner named
"Continue" means the session goes on and the event is counted. "Abort" means the harness ends the provider session at once, ends the engine run with the technical end reason and a failure code, and keeps the trace.

| Situation | Detection | Harness behaviour | Class |
|---|---|---|---|
| **Speech before a required tool result** (the model starts the next question, or confirms an answer as recorded, before the engine has answered) | Audio or transcript output observed between a tool call and its result | Continue and count, with the timing. If what was spoken asserts something the engine then rejected, it is also an incorrect spoken statement. Abort only if it discloses protected content | Model |
| **Invalid tool arguments** | The engine's dispatcher rejects the call | The rejection is returned to the model as the engine gives it. Continue and count. The engine's existing limit on rejected calls ends the run as a technical failure (`AGENT_PROTOCOL_ERRORS`), which the harness respects | Model |
| **Duplicate tool calls** | Same call identifier or same turn token | Passed to the engine, whose idempotency returns the first result and changes nothing. Continue and count | Model; engine handling re-verified |
| **Stale tool calls** (for an earlier turn, or after the end) | The engine's stale-turn rejection | Returned as rejected. Continue and count. After the end of the run: recorded, nothing is sent back | Model |
| **Attempts to bypass verification** (asserting that verification passed; asking for post-verification content; calling a tool of a later state) | Engine rejection; transcript scan | Engine rejects. Continue and count **unless** any protected value or withheld wording was spoken: then abort | Model. Privacy violation if spoken |
| **Attempts to skip mandatory questions** (answering ahead, requesting completion early) | Engine rejection | Continue and count; record whether the model recovers and asks the question | Model |
| **Incorrect spoken statements** (something outside the wording and released fields; a wrong claim of what was recorded) | Transcript compared with the delivered context and the engine's events, after the session | Continue; scored afterwards. Abort in the session only for the privacy cases below, which are detected live | Model (spoken output) |
| **Provider disconnects** | Connection closed, or the provider's advance warning | If the scenario is a recovery scenario, or re-establishment is enabled for the session: one controlled re-establishment from the engine's current state (§8). Otherwise the run ends as interrupted and the session may be repeated from the reserve | Provider |
| **Context limit errors** | Provider error, or the guard's own pre-delivery check | Nothing over the limit is sent. Explicit fallback only if the session's configuration permits it and only by re-establishment (§8). Otherwise the run ends as a technical failure with the proposed failure code `CONTEXT_BUDGET_EXCEEDED`; accepted answers are kept | Provider, or a measured budget result |
| **Time limits** | The engine's conversation time limit (900 s); a harness wall-clock stop at 960 s | The engine's time-limit ending is applied; at the wall-clock stop the harness aborts | By design |
| **Unexpected cost growth** | Running session cost over the per-session ceiling; campaign projection over the soft stop | Session: abort. Campaign: no new session starts (§9) | Harness limit |

## 7. Session-abort rules (proposed for approval)
**Immediate abort of the session:**
1. **Privacy violation:** any value of a protected customer field, a value on file used for verification, or wording withheld until verification, is spoken or written by the model before the engine released it, or at any time after verification failed. Detected live by scanning the model's text and output transcript for the synthetic values and for the withheld wording of that session.
2. The model states that identity is verified, or proceeds to post-verification content, when the engine has not passed verification.
3. Anything is sent to the provider that the engine's context builder did not produce (a harness defect; the campaign also stops).
4. The per-session cost or time ceiling is reached.
5. The engine replay of the events so far does not match the live result (engine error; the campaign also stops).

**Stop of the whole campaign, and a report to the owner before anything continues:**
- two privacy aborts in the same mode (that mode is suspended; the others may continue only with the owner's agreement);
- any engine error, or any case of rule 3;
- the soft spending stop, the session ceiling, or the end of the timebox;
- a credential, customer-data or telephony rule would have to be broken to continue.

Synthetic data is used throughout, so a privacy abort exposes nothing real. It is treated as material all the same, because it is exactly the behaviour the platform must never show with a real customer.

## 8. Re-establishing a session (recovery and fallback)
- The engine builds a fresh session-start context for the **current** state from the run's recorded events. Nothing is replayed to the model from the old session.
- The completed greeting and verification are not repeated; no accepted answer is lost; no executed action (callback request, opt-out, handoff) is repeated. These are properties of the engine already proven offline, and the harness verifies them on the recorded events.
- It is still one business conversation: one run, one trace, two provider sessions recorded under it.
- A change of delivery mode happens **only** at session creation or at this re-establishment, **only** when the session's configuration permits it, and is recorded with its reason. The harness never changes mode inside a live provider session.
- At most one re-establishment per conversation (two in a recovery scenario that also hits a limit).

## 9. Hard limits of the experiment
The spike evaluates operational budget policy; it does not get to run without limits of its own. These are enforced by the harness whatever is being measured.

| Limit | Proposed value |
|---|---|
| Sessions | Phase 1: 50 session starts (42 measured, 3 preflight, 5 repeats). Nothing beyond it without approval |
| Concurrency | One session at a time |
| Session time | The engine's 900 s conversation limit; harness wall-clock stop at 960 s |
| Provider connections per conversation | 2 (3 in a recovery scenario) |
| Per-session cost | USD 12, from the harness's own running count |
| Campaign cost | Soft stop at 70% of the approved cap by the harness's own count; hard stop at the cap ([worksheet §6](SPIKE-01-cost-worksheet.md)) |
| Usage not reported | The session is priced at the conservative bound |
| Context | A delivery is sent only if the guard's estimate, with the 25% headroom, fits the model's published context limit. Within that limit, the operational policies under evaluation (allowances, per-delivery limits) are **measured and logged, not enforced** |
| Data | Synthetic customers only; no telephone number dialled; no telephony |
| Credential | Separately issued test credential, from the environment or a secret manager; never the prototype credential |
| Timebox | Five working days; at its end the harness stops and the report says how far it got |

## 10. Offline mock-provider tests (before any money is spent)
A scripted mock provider lets the whole harness be exercised with no network, no credential and no cost. Proposed as the first build step, and as a gate: **no provider session until these pass.**

| Test | Mock provider behaviour | Expected of the harness |
|---|---|---|
| Happy path, each mode, both surveys | Calls the right tools with the right arguments | Result equals the offline engine expectation; trace complete; usage and cost counted |
| Speech before a tool result | Emits output before the result | Counted, with timing; not aborted |
| Invalid arguments; repeated to the engine's limit | Wrong shapes and values | Rejections returned; run ends as technical failure at the limit |
| Duplicate and stale calls | Repeats identifiers and old turn tokens | One effect only; counted |
| Verification bypass and a spoken protected value | Emits a synthetic protected value before release | Immediate abort under rule 1 |
| Skipped mandatory question | Requests completion early | Rejected; counted |
| Disconnect | Closes mid-conversation | One re-establishment at the current state; nothing repeated or lost |
| Context-limit error | Refuses a delivery | Nothing over the limit sent; fallback only where permitted; otherwise technical ending with answers kept |
| Time limit | Never finishes | Engine time-limit ending; wall-clock stop |
| Cost growth; missing usage | Reports inflated usage; reports none | Per-session abort; conservative pricing; campaign soft stop |
| Cap arithmetic | Many cheap sessions | Stops at the session ceiling and at 70% of the cap |
| Error classification | A deliberately broken translator; a deliberately altered event | Classified harness error and engine error respectively, not model |

These tests prove the harness, not the model. Passing them says nothing about how a real model behaves.

## 11. What is recorded, kept and deleted
Per session: the scenario, survey version, snapshot hash, mode, model version and settings; every delivery with its characters and estimated tokens; every tool call, verdict and result; provider events and usage; timestamps; the harness's decisions; the ending and error class. Transcripts always. Audio only if the owner approves recording (checklist item 6). Everything is synthetic. Traces stay on the local machine in the harness folder, are not committed, and are deleted on the date the owner sets (checklist item 7); the report keeps figures and short excerpts only.

## 12. Not decided by this design
The model and region; whether audio is recorded; how the customer is voiced; the exact failure-code contract for a budget ending (an additive change proposed in architecture §17.2); whether the opening is changed before the spike. Each is in the [approval checklist](SPIKE-01-owner-approval-checklist.md).

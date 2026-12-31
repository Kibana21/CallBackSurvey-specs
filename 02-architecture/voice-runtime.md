# Voice runtime

**Design status (v0.2.0):** Provisional pending SPIKE-01 (Gemini Live feasibility). Prototype runtime behaviours (barge-in, VAD defaults, browser echo gate, mic gating before start, maximum call duration, optional warm line) are retained as requirements BEH-020..BEH-026 in `01-requirements/conversation-behaviour-requirements.md` unless replaced by an approved decision.

## Architectures
Initial: Gemini Live native speech-to-speech using existing demo as reference, behind provider interface. Later: OpenAI Realtime speech-to-speech; GPT-Live with client-managed backend or other approved mode; optional STT/text/TTS chained pipeline. Support only explicitly tested features. Business persistence is independent of voice SDK; ADK may remain within Gemini adapter.

Interfaces: VoiceProvider (connect, send audio, update context/tools if supported, cancel audio, tool result, close, events), AudioTransport (browser, fake, later Genesys/SIP); capabilities include supported input/output formats, VAD, interruption, update semantics, recording/reflective input, limits, region and delegation. Capability mismatch blocks start rather than silently weakening mandatory gates. Pin provider/model/voice/profile and capability snapshot per attempt; session reconnect preserves protected authorised state but never blindly marks omitted questions answered.

## Audio processing
Negotiate format (sample rate, channel count, encoding, frames); validate inbound size/timestamps; decode telephony companding if used (e.g. G.711 8 kHz), resample to provider-required PCM with tested quality; downsample/encode returned speech for transport. Upsampling does not restore lost frequency information. Support bidirectional streams, monotonic offsets, bounded audio queues and backpressure; do not block pipeline on database polling. Record customer and agent tracks at media boundary when authorised; capture delivered playback/truncation if observable, checksum, duration/format/offset and partial/missing state. Mixed track optional. Browser recordings alone are not reliable evidence.

## Call/session lifecycle
Test browser mode uses authorised stream grant; no telephony or real numbers. Start attempts only after policy/assignment and version checks. Maintain attempt/session IDs and events even if model doesn't finish. On connection lost reconcile provider call, cancel pending audio, checkpoint state. Initial pilot fails closed on unresolved connection, no unapproved mid-call provider substitution. Later resumption permitted only with tested state reconciliation. Silence timer starts after delivered speech finishes or last meaningful caller activity, not model audio generation. Ordered inactivity steps; hard max duration; user turn not inferred from noise.

## Observability
Measure connection setup, first audible greeting, caller end-of-turn to first useful audible reply, VAD, model/tool duration, playback queue, interruption/cancel, lost frames, error and usage. Report p50/p95 by model/transport/scenario; acknowledgements not counted as useful answers. Record timestamped normalised events and correlation IDs without raw PII in ops logs. Provider costs stored with currency, meter units, estimate vs billed where available; no made-up pricing.

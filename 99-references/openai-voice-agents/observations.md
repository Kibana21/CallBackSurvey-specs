# OpenAI voice-agent design references
Reviewed 31 Dec 2026 via public documentation:
- https://developers.openai.com/api/docs/guides/voice-agents — realtime speech-to-speech, GPT-Live separate delegation, chained pipelines, evaluation in stages, audible response timing and backend ownership.
- https://developers.openai.com/api/docs/guides/voice-prompting — labelled prompts, tone/clarification, exact entity capture, state descriptions/goals/transitions, dynamic context/tools on supported Realtime sessions.
- https://developers.openai.com/api/docs/guides/realtime-conversations — session lifecycle and supported session updates, events, turn detection/tool calls.
- https://developers.openai.com/api/docs/guides/live-delegation — client vs Responses delegation; application owns permissions, context and business task state.

User-provided screenshot depicts explicit states (id, description, instructions, examples, transitions) and relevant context in prompt. Adaptation: typed graph in Survey Studio + Python execution and prompt compilation, scoped context rather than unrestricted inputs, provider capability contract, controlled playback and tool permissions, independent test harness and timing measures. Gemini Live remains first adapter; no requirement to deploy all architectures. API/provider behaviours must be reverified at implementation, particularly sessions, audio formats, regions and limits.

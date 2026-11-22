# Safe plan: Tutor Buddy tool-turn latency

## Status

Planned only. No bridge behavior, Edge Function, firmware, database, or AMIE change is authorized by this document.

## Evidence

- tb2 canary had no AFE flood, MCP failure, `1006` close, or device stall.
- First-audio samples still ranged from 342 ms to 2,503 ms; the high sample followed cancelled/continued response work.
- `realtime_client.go` sends a `function_call_output` after each completed Tutor tool and asks Realtime to continue; sequential `board_ask` and `board_record_answer` operations can therefore defer first audio behind multiple model-plus-Edge round trips.
- Existing timing marks identify speech, response creation, and first audio, but not per-tool emit, execution, result-send, or post-tool audio latency.

## Invariants

1. Do not alter AMIE, the web Tutor release, parent dashboards, database/RLS semantics, or board correctness.
2. Keep all experiments opt-in through `STACKCHAN_TUTOR_*` flags and instantly reversible by configuration plus Tutor-only bridge restart.
3. Never restart `stackchan-tutor-buddy` unless the three-minute activity check is zero; never touch port 12800.
4. No transcript, answer value, child identifier, image, token, or tool payload enters new telemetry.

## Phase A — measurement only

Add transcript-free timing fields, default enabled only when existing timing logs are enabled:

- `tool_call_emitted` with tool name only;
- `tool_exec` duration with tool name and success/error class only;
- `tool_result_sent`;
- `post_tool_first_audio` tied to a response sequence number;
- `opus_encode` and `device_send` durations/counters if they can be measured without hot-path allocation.

Tests must prove redaction and prove a tool error still reaches the model unchanged.

Acceptance: one tool-heavy canary can attribute delay to model deliberation, Edge execution, bridge response chaining, or device playback.

## Phase B — one reversible mitigation at a time

Evaluate in this order:

1. **Spoken acknowledgement before tool work.** Tutor instructions request a short acknowledgement in the same response as a board tool when pedagogically appropriate. This changes prompt behavior only; no local synthetic audio.
2. **Batch board operation.** Add a new explicit combined operation only if the web/robot board contract can atomically preserve `board_ask` and `board_record_answer` state, error semantics, idempotency, lease checks, and FSRS effects.
3. **Deferred reconciliation.** Only for operations whose result is not required for a spoken answer, return an explicit pending state and reconcile on poll. Never make grading, answer recording, or rewards fire-and-forget.
4. **Transport optimization.** Reuse HTTP transport/keep-alive only after timings prove the Edge request is material. Do not relocate authoritative board state into the bridge in this packet.

## Rejected approaches

- Fire-and-forget grading/rewards: risks data loss and breaks learner feedback.
- Local filler speech/earcon: creates a new audio product behavior and can interfere with barge-in; defer until a separate UX review.
- Changes to VAD, noise suppression, or firmware: not supported by the no-stall canary evidence.

## Tests and rollout

1. Add focused Go tests for every timing phase and redaction behavior.
2. Run the Docker Go suite; distinguish the known logo-asset failure from new failures.
3. Build a Tutor-only image. Do not deploy it yet.
4. With owner approval and an idle activity check, restart only `stackchan-tutor-buddy`.
5. Run 30–50 supervised turns with separate non-tool and tool-turn distributions.

## Promotion / rollback

- Non-tool p95 speech-end-to-first-audio <= 1,000 ms.
- Tool-turn target is set after Phase A establishes the component budget; no claim of <=1,000 ms for a turn requiring multiple authoritative round trips.
- Zero AFE flood, MCP timeout, device stall, and unexpected `1006` close in the canary.
- Rollback: set any new `STACKCHAN_TUTOR_*` flag false, then—only when idle—restart the Tutor container to the previous image.

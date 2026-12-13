# Tutor Buddy Stop-Flow Plan Evaluation Handoff for Claude

## Purpose

Please independently review the proposed reliability plan for the StackChan Tutor Buddy robot's end-session flow. This is a design and safety review, **not authorization for production changes**. Identify correctness gaps, unsafe assumptions, missing tests, and simpler alternatives.

Do not request or include credentials, Wi-Fi details, child speech, child records, images, transcripts, device identifiers, raw logs, or production secrets.

## Product and safety boundary

Tutor Buddy is an additive child tutoring feature of Visionary AI Coach.

- The robot connects to an isolated hosted Tutor gateway on the Batman/Hostinger VPS; laptop connectivity is not required for normal hosted use.
- Gateway is configured with one fixed parent-controlled subject mode: `math`, `reading`, `science`, or `bible`. The device cannot choose its mode.
- Current safe household baseline is **Math**. Bible is paused after an unsuccessful canary.
- Do not modify AMIE prompts, AMIE functions, AMIE Realtime client, Coach behavior, billing, Stripe, Prodigi, Apple Music, shared feature flags, unrelated RLS, or Hermes port 12800.
- Do not weaken ownership, consent, child privacy, lease, idempotency, quiz, FSRS, or deletion controls.
- Production database migration history is immutable. Enterprise database work remains gated by a Supabase development-branch replay failure.
- Robot firmware, NVS, OTA endpoint, reboot, and Wi-Fi changes are out of scope for this review.

## Relevant architecture

1. StackChan connects over WSS to the hosted Go gateway container `tutor-gateway`.
2. The gateway runs a Realtime client that receives child speech-to-text events and sends Tutor system messages/responses.
3. Server-side Tutor Edge Functions control lesson policy and reject model-driven `end_session` unless timer/lease/policy conditions permit it.
4. Child-initiated ending is intentionally handled by the gateway, not by a model tool call.
5. The gateway logs redacted categorical markers only; it must never log raw child speech for this diagnostic path.

## Intended stop contract

The desired behavior is deliberately two-step:

1. A short explicit stop-like utterance opens a 15-second confirmation window.
2. The robot asks one clear question: whether to end the lesson.
3. A fresh, intentional confirmation causes one short goodbye, one controlled hang-up, and one persisted session.
4. A clear decline resumes the lesson.
5. A timeout returns to idle. It must not leave a stale window or auto-end the lesson.
6. Generic `bye` must remain non-confirming.

## Evidence from household canaries

### What worked

- Hosted gateway health, TLS/WSS routing, and loopback OTA checks were healthy.
- Container restart count remained zero through the reviewed releases.
- The initial lifecycle race was found and fixed: a response being cancelled could be incorrectly bound as the confirmation prompt.
- An isolated Go test now models: cancelled lesson response → confirmation response → explicit second stop request.

### What failed

The later Bible canary had this redacted aggregate outcome:

| Marker | Count |
|---|---:|
| Stop candidates | 3 |
| Confirmation prompts | 3 |
| Accepted confirmations | 0 |
| Controlled hang-ups | 0 |
| Unmatched confirmations | 2 |
| Ignored duplicate stop attempts | 3 |
| Transport EOF markers | 8 |
| Gateway restarts / auth / panic / fatal | 0 / 0 / 0 / 0 |

The child received prompts but could not complete a controlled close. The sessions eventually ended through transport EOF rather than the intended hang-up path. This is a reliability failure, not evidence of an AMIE, Coach, RLS, or database problem.

## Changes already implemented and tested locally

The bridge branch is `visionary-tutor` in the Visionary fork.

- `fd3dda1` — waits for the cancelled response to finish before requesting/binding the confirmation prompt.
- `85e51ae` — adds a real confirmation expiry timer, one bounded recovery prompt, and a narrow decline path.
- `d4908d7` — accepts bounded wake-word and polite confirmation variants inside an already-active confirmation window.

The current matcher safeguards are:

- Confirmation is only evaluated after a separate candidate opened the window.
- Input is normalized; common wake-word/product-name tokens are removed before evaluation.
- Negated input is rejected.
- Input length is capped at ten normalized words.
- Generic goodbye remains non-confirming.
- Short affirmative replies (including "yes please") are accepted only in the active window.
- Longer affirmatives must carry direct end/stop intent.
- One unmatched reply can trigger one recovery prompt but does not extend the 15-second window.

Focused stop-flow tests and the full Go package `./internal/service/ai` passed in isolated containers for these changes. The latest variant release was built and deployed with a protected VPS rollback receipt; deployment health passed, but an owner-present acceptance canary has not yet proven the new version.

## Current concern

Even after the recovery release, a later attempted session did not produce a controlled close. Redacted markers showed one candidate, one prompt, one unmatched reply, one recovery prompt, one expiry, zero accepted confirmation, then connection closure. There was no active server socket afterward.

This means the main unresolved question is not whether the lifecycle state machine runs, but whether speech-to-text output during the confirmation exchange is sufficiently predictable to use a voice-only second step without frustrating the child.

## Proposed next plan

### Phase 0 — containment

- Keep the gateway in Math.
- Keep Bible paused.
- Retain current source/image/configuration rollback receipts.
- Do not restart the gateway while any activity marker exists in the prior three minutes.

### Phase 1 — make confirmation diagnosable without child content

- Add aggregate-only reason categories for a rejected confirmation, such as: `negated`, `too_long`, `not_affirmative_or_end_intent`, `expired`, and `transport_closed`.
- Do not log transcript text, identifiers, or lesson content.
- Confirm one controlled session close produces exactly one candidate, prompt, confirmation, hang-up, and persisted session marker.

### Phase 2 — decide whether voice-only confirmation remains appropriate

Evaluate these mutually exclusive designs:

1. **Current bounded voice confirmation, improved telemetry**: retain the second spoken step, but tune only from aggregate rejection categories.
2. **One explicit phrase after a prompt**: ask the child to repeat a single short phrase; accept only its normalized forms. This is predictable but may remain brittle under ASR.
3. **Parent/web end-session control as an additive fallback**: offer an authenticated parent-facing end control for a paired active robot lesson. It must be server-authorized, child-safe, and not permit arbitrary device control. This could coexist with the voice path rather than replace it.

Do **not** recommend auto-ending after a first ambiguous stop phrase, ending on generic `bye`, or accepting model-directed `end_session` as a substitute for deterministic policy.

### Phase 3 — test before deployment

Required tests:

- Exact confirmation, polite confirmation, and wake-word-suffixed confirmation.
- Negations, generic goodbye, unrelated affirmative conversation, long utterance, and delayed reply rejection.
- One recovery prompt maximum, no extension of the confirmation deadline.
- Timer cleanup after timeout, decline, successful confirmation, connection closure, and session teardown.
- Fake Realtime ordering: active response cancellation, response completion, prompt response creation/completion, confirmation, goodbye, controlled close.
- No duplicate goodbye, hang-up, or persisted session under retries/races.

### Phase 4 — controlled deployment and acceptance

- Build from reviewed source only after focused and full bridge tests pass.
- Snapshot current source/configuration/image into a root-only release receipt.
- Stage and hash-verify only changed Tutor bridge files.
- Build without touching the running container.
- Require a fresh three-minute zero-activity gate before recreating only `tutor-gateway`.
- Verify running state, zero restarts, Math mode, loopback OTA health, source hash match, and aggregate startup markers.
- Run one owner-present Math canary.

Acceptance requires: one candidate, one prompt, one accepted confirmation, one controlled hang-up, one persisted session, and zero transport EOF/auth/panic/fatal/restart markers for that canary.

## VPS rollback outline

Each release has a protected receipt under:

`/opt/tutor-gateway/releases/<timestamp>/`

It includes the previous runtime source, Tutor environment configuration, Compose configuration, image identity, and hashes. A rollback restores only the captured Tutor runtime files/configuration, rebuilds/recreates only `tutor-gateway` after the activity gate, and rechecks loopback OTA health. It does not alter application deployment, database, AMIE, Coach, or robot firmware.

## Enterprise status (context only)

Outside-family robot enrollment remains blocked. A disposable local Supabase replay exposed multi-step schema/migration drift before the known support-ticket failure. Production history and data have not been changed. Synthetic Tutor safeguards passed locally, but healthy-branch validation is still required for activation/revocation, RLS, export/deletion, and atomic board operations.

## Questions for Claude

1. Is the current active-window-only confirmation design safe enough for child use, or is a parent/web fallback required before more voice tuning?
2. Are the proposed parser bounds sufficient to prevent accidental session closure while avoiding ASR brittleness?
3. What aggregate-only telemetry would most efficiently distinguish ASR mismatch from state-machine/race failure?
4. Are there timer, cancellation, or cleanup races missing from the test plan?
5. What should the precise acceptance and rollback criteria be for a household canary?
6. Which parts should remain blocked behind Supabase branch recovery and counsel review?

## Requested response format

Please return:

1. A prioritized risk assessment.
2. A critique of the three end-session design options.
3. Concrete test cases or state-machine corrections.
4. A minimal, safe next implementation packet.
5. Clear do-not-change boundaries protecting Visionary AI Coach and AMIE.

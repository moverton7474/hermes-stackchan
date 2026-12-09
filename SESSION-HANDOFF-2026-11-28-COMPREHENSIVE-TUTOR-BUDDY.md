# Comprehensive Tutor Buddy Continuation Handoff — November 28, 2026

## Mission and ownership

Tutor Buddy is additive to Visionary AI Coach. The Tutor engineering owner controls Tutor changes in the shared app, feature flags, Supabase surfaces, bridge, and deployment. Do not modify AMIE prompts/functions/clients or Coach behavior unless a child-data-isolation change is strictly necessary, forward-only, and covered by tests. Dot handles launch preparation separately; route launch QA findings to Tutor engineering.

## Current launch candidate for the December 15 invited free cohort

| Item | Verified value |
|---|---|
| Candidate app commit | `b004d44703ffa8ca3399cb3c82f50457637a96cd` (`b004d44`) |
| Candidate preview | `https://ai-coach-review-h1qe2vbiz-gf-accelerate-llcs-projects.vercel.app` |
| Preview state | Vercel Ready; preview-only, no public-domain assignment; direct unauthenticated request is Vercel-protected (302) |
| Candidate verification | 124 focused Tutor/Coach/AMIE tests; `tsc --noEmit`; Vite production build + bundle budget; isolated Go latency-tool test |
| Production enrollments | Not authorized by this handoff; no outside-family enrollment executed |

### Full Tutor Buddy software access for invited web users

- Parent-managed child profile and consent flow.
- Tutor dashboard with skills/progress, study sessions, needs review, content, parent settings, study schedule, weekly report, and rewards/progress display.
- Web Tutor voice, Math default mode, Reading fluency/comprehension, Science, and Bible modes.
- Live whiteboard, board answer guardrails, REST fallback when browser Realtime is unavailable, quiz, homework help, flashcards, and child curriculum/content workflows.
- Parent data controls: Tutor data export/deletion flows; direct child-profile deletion is blocked in favor of the audited purge route.
- Tutor-only emergency gate `tutor_buddy_enabled`, currently enabled. Disabling it unmounts Tutor navigation, Tutor route, board mirror, and robot lesson banner without changing Coach or AMIE.

### Outside-family web cohort gates that remain

- Counsel-approved consent/privacy language is required before broad enrollment.
- Supabase disposable branch replay must be healthy before activation/RLS/atomic-board synthetic tests are considered complete.
- No claim that the robot is included in invited web software access.

## Robot readiness is separate from web software readiness

### Household robot canary: verified

- One StackChan reaches the hosted TLS/WSS Tutor gateway at `tutor-gateway.visionaryai.marketing` without a laptop connection.
- Hosted gateway has loopback-only container binding, public TLS OTA/WSS routes, denied public root, and a root-only release receipt.
- Owner-present restore-from-archive rehearsal passed: verified image reloaded, `tutor-gateway` recreated, OTA validated, robot reconnected, and a new hosted Tutor session persisted.
- Laptop bridge, factory `ota_0`/tb1 path, encrypted flash/NVS backups, and the archived gateway image/configuration remain rollback assets.

### Robot readiness: not ready for outside-family enrollment

- Current device enrollment still needs one-time activation/revocation. Device identity headers alone must never become authorization.
- Hosted first-audio telemetry remains above enterprise p95 target on tool-heavy board turns; latest measured 24-hour distribution before this handoff: 67 samples, p50 690 ms, p95 4,445 ms, max 12,916 ms.
- The atomic `board_show_and_ask` contract is documentation/test preparation only and is not registered in live Tutor tools.
- Do not flash, reboot, alter Wi-Fi/NVS, or change an OTA endpoint without explicit owner-present confirmation, fresh encrypted backup/readback, and documented rollback.

## Parent consent, isolation, and data-rights evidence

| Control | Evidence |
|---|---|
| Parent consent and settings | `components/TutorConsentGate.tsx`, `components/TutorParentSettings.tsx`, Tutor consent/policy tests |
| Parent-controlled export/deletion | `supabase/functions/tutor-data/`; audited purge protections in `20261127152147_tutor_child_purge_guard.sql` |
| Child ownership isolation | `child_profiles`, Tutor source/session RLS checks; synthetic design requires Parent A/B and Child A/B denial tests |
| Knowledge isolation | `20261127151613_tutor_child_team_visibility_guard.sql`; child sources are `team_visible=false`, excluded from adult AMIE context/team access; Homework Help scoped to matching `child_id` |
| Production read-only evidence | Owner saw expected child resources; unrelated authenticated and anonymous role checks saw zero child profile/session/source rows |
| Regression evidence | Focused privacy/data-rights, AMIE-isolation, Tutor Board, mode, and gate suites; latest cohort candidate verification: 124 tests |

No raw child transcript, image, Wi-Fi credential, device secret, or production export belongs in launch QA artifacts or support tickets.

## Shared surfaces: change-control warning for Coach and free-print work

Tutor shares the Vite app shell (`App.tsx`), signed-in navigation, Supabase Auth project, `public` schema, shared `feature_flags`, Supabase client/bundle, shared Knowledge Base infrastructure, model quota/configuration, notifications/email infrastructure, and Vercel deployment project with Coach/AMIE and free-print work.

Before changing any shared surface, launch/print owners must send the proposed file, migration, table/function, flag, environment, and deployment target to Tutor engineering. In particular, do not change `App.tsx`, `lib/feature-flags.ts`, shared Supabase migrations/RLS, shared knowledge queries, authentication/session handling, or Vercel project/environment settings without Tutor review. Tutor’s default-on gate exists specifically to shut off the Tutor surface without altering Coach/AMIE.

## Active external blocker

Supabase development branch replay reports `MIGRATIONS_FAILED` for every listed branch, including `main`. A Supabase Support request was submitted November 28 for project `edaigbnnofyxcfbpcvct`, requesting branch provisioning/replay recovery only. Do not repair, reset, rebase, rewrite, or delete production migration history.

### Fresh diagnostic evidence

- Ticket: `SU-572615`; Supabase AI support escalated the issue to a human engineer.
- Retained no-data diagnostic branch: `codex/tutor-replay-diagnostic-20261128` (`gupzrbmevxoownwmfaxz`).
- At 2026-11-28 07:52 UTC, replay failed with SQLSTATE `42P01`: `public.support_tickets` does not exist while a historical migration executes `DROP POLICY IF EXISTS "Users can view own tickets" ON public.support_tickets`.
- On 2026-12-08, a disposable local Supabase replay of the copied migration chain failed earlier at `20250110120000_voice_coach_vision_boards.sql` with SQLSTATE `42P01` (`vision_boards` absent). This proves migration/schema drift is multi-step; it is not safe to "fix" with a single forward-only migration.
- The exact error and a request for the supported repair were replied to Support. This is an ordering/guard failure in branch replay; do not edit the applied historical migration or production history until Support provides its recovery direction.
- Local fixture-only safeguard validation passed on 2026-12-08: 171 tests across child authentication, data rights, leases, policy, quiz integrity/idempotency, enterprise preparation, and AMIE child-knowledge isolation. This is useful pre-branch evidence but does not replace live/disposable-branch RLS validation.

## Safe preparation already completed

- App commit `b004d44`: atomic-board contract, device activation/revocation design, preparation tests, and removal of an unreferenced Next-only page; no live Tutor behavior change.
- Bridge commit `d48a17d`: `server/cmd/tutor-latency-report`, an offline numeric-only first-audio report; it accepts operator-provided transcript-free lines on stdin and has no runtime bridge wiring.
- Bridge commit `9689bde` (pushed to the `visionary-tutor` branch of the Visionary fork): fixed parent-gateway mode handoff. `STACKCHAN_TUTOR_MODE` accepts only `math` (default), `reading`, `science`, or `bible`; invalid/unset values fall back to Math. The gateway sends that value only to the trusted `tutor-robot-session` instructions action, where the existing server validation remains a second check. The robot/device cannot choose it. Focused isolated Go tests passed. The reviewed image was built and deployed to Batman with the safe Math default after a zero-activity gate; post-deploy evidence was zero restarts, loopback/public OTA 200, public root 404, and zero aggregate critical markers. A physical non-Math canary is still owner-present work. Rollback is the pre-change source/image receipt at `/opt/tutor-gateway/releases/subject-mode-20261128/`, then removing the variable or setting it to `math` before recreating only `tutor-gateway` after a fresh activity gate.
- **Dec. 9 stop-flow release:** Bridge commit `fd3dda1` fixes the Realtime response-lifecycle race found during household sessions where a child repeated the explicit end request. The controller now waits for the cancelled lesson response to finish before sending and binding the dedicated confirmation prompt. Its new sequence test covers cancelled lesson response → prompt response → fresh explicit confirmation; focused confirmation tests and the complete `internal/service/ai` package passed in an isolated Go container. The hosted `tutor-gateway` was rebuilt and recreated only after a fresh three-minute zero-activity gate. It is running with zero restarts, healthy loopback OTA, and zero aggregate startup error markers. Current gateway mode is Math. Rollback source/configuration/image receipt: `/opt/tutor-gateway/releases/20261209T090000Z-stop-confirmation-race/`; restore its two `.pre` source files, rebuild/recreate only `tutor-gateway` after a fresh zero-activity gate, and confirm loopback OTA. This does not replace an owner-present Math reliability canary; Bible remains paused.
- **Dec. 9 stop recovery release:** A later Bible canary had three candidate/prompts but zero accepted confirmations and ended through transport EOF. Math was restored immediately. Bridge commit `85e51ae` preserves the two-step confirmation safeguard while recognizing short, non-negated natural variants only during an active window; it adds a real expiry timer, one bounded recovery prompt, and a narrow decline path. Focused stop-flow tests and the full `internal/service/ai` package passed in an isolated Go container. The hosted Math gateway was rebuilt/recreated after a zero-activity gate, with zero restarts, healthy loopback OTA, zero startup-critical markers, and staged source readback verified. Rollback source/configuration/image receipt: `/opt/tutor-gateway/releases/20261209T-stop-recovery/`. Complete an owner-present Math canary before any further Bible work.
- Reading canary correction: the first owner-present Reading attempt ended immediately after the passage because the model called `end_session`; aggregate evidence ruled out a network, watchdog, policy, authorization, EOF, panic, fatal, or container-restart cause. Math was restored. App commit `3c6aea2` deployed Tutor-only `tutor-robot-session` version 55, which now accepts a model `end_session` only after the real timer fired or a server-side lease/policy ended the lesson. Explicit child goodbyes still use the bridge's deterministic stop handler. The second owner-present Reading retest passed: one persisted session, one explicit stop phrase/hang-up, zero model end accepts/refusals, and zero reliability markers. Gateway is currently configured for Reading; restore Math with a fresh activity gate if a future canary fails.
- Stop-confirmation correction: a Science canary produced a false-positive deterministic stop phrase despite no explicit goodbye. Math was restored. Bridge commit `2892c42` adds a 15-second per-session confirmation window: a possible stop asks the child to say “yes, end it”; only that narrow second phrase invokes the existing controlled hang-up. The owner-present Math retest passed with two confirmation prompts, one hang-up, one persisted session, and zero restart/stall/EOF/authorization/panic/fatal markers. Keep Science and Bible canaries paused until this recovery evidence is included in their canary plan.
- Science canary retest: bridge commit `cd0a01c` added full deterministic coverage for unrelated speech, expired confirmation, and fresh explicit confirmation. The owner-present Science retest then passed. Its isolated three-minute aggregate window recorded one confirmation prompt, one controlled hang-up, one persisted session, and zero restart/stall/EOF/authorization/panic/fatal markers. The extra end delay is expected from the confirmation-and-goodbye exchange. Science is household-canary-validated; Bible is the next separate canary.
- Hosted restore/reconnect evidence is documented in app commit `b2f2f6d` and `docs/ROADMAP.md`.
- Tutor gate is in app commit `1a299e7`; migration filename alignment is in `952c89b`.

### Deferred subject/persona work

- A parent-dashboard, per-device mode picker requires a forward-only preference migration and synthetic RLS tests, so it remains blocked by Supabase branch-replay recovery.
- Reading is the dedicated Language Arts capability. A separate English/Language Arts mode must not be approximated by arbitrary prompts.
- Do not add AMIE personas, real-person imitation, arbitrary prompt text, or cloned voices to Tutor Buddy. Any later teaching-style presets must be fixed, child-safe labels and independently tested.

## Resume order after Supabase Support recovery

1. Confirm a freshly created no-production-data branch reports healthy.
2. Run synthetic Parent A/B, Child A/B, Device A/B tests for RLS, source privacy, lease expiry, purge, activation/revocation, credential replay, idempotency, quiz/reward/FSRS, and atomic-board retries.
3. Implement forward-only activation/revocation schema and gateway validation behind default-off Tutor-only compatibility flags.
4. Implement the atomic board operation only after its transaction/idempotency suite passes; retain existing individual board tools as rollback.
5. Use `tutor-latency-report` to compare no-tool, one-tool, and multi-tool turns. Require p95 improvement before robot promotion.
6. Require counsel-approved privacy/consent wording and owner sign-off before any outside-family robot enrollment.

## Exact note for Dot — delivered November 28

> **Tutor Buddy December 15 free invited cohort — candidate and scope**
>
> Candidate: `b004d44703ffa8ca3399cb3c82f50457637a96cd` (`b004d44`). Preview: `https://ai-coach-review-h1qe2vbiz-gf-accelerate-llcs-projects.vercel.app` (Vercel Ready; protected preview, not public production).
>
> Invited web-software access includes parent-managed child profiles/consent, Tutor dashboard/progress, web voice tutoring in Math/Reading/Science/Bible modes, whiteboard with Realtime fallback, quiz/homework/flashcards/content, parent settings, and audited data export/deletion controls. The candidate passed 124 focused Tutor/Coach/AMIE tests, `tsc --noEmit`, and the production build.
>
> Web readiness is separate from robot readiness. Household hosted robot canary and restore/reconnect passed, but outside-family robot use is blocked by one-time activation/revocation, synthetic branch validation, tool-heavy p95 latency remediation, and counsel-approved consent/privacy text. Do not represent the robot as included in the invited web cohort.
>
> Evidence: child sources are excluded from adult/team context; direct child deletion is routed through audited purge controls; unrelated authenticated/anonymous read-only checks returned zero child resources. Do not alter shared `App.tsx`, feature flags, Supabase Auth/RLS/knowledge surfaces, or Vercel project settings without Tutor engineering review: Coach and free-print share those surfaces.

## Next-session prompt

```text
Continue Tutor Buddy as sole engineering owner. Read C:\Users\mover\hermes-stackchan\SESSION-HANDOFF-2026-11-28-COMPREHENSIVE-TUTOR-BUDDY.md end to end before edits. Check the Supabase Support response and branch status first. Do not modify AMIE/Coach, production migration history, shared RLS, robot firmware/NVS, or outside-family enrollment until the documented gates pass. Preserve the laptop bridge and hosted rollback artifacts.
```

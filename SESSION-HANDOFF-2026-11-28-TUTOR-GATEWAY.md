# Tutor Gateway Continuation Handoff — November 28, 2026

## Live-safe status

- Household StackChan operates wirelessly through `tutor-gateway.visionaryai.marketing`; laptop bridge remains fallback.
- Hosted restore-from-archive rehearsal and physical reconnect passed. Gateway public root remains denied; OTA remains TLS reachable.
- Tutor-only `tutor_buddy_enabled` gate is deployed and enabled. It can unmount Tutor navigation, board mirror, and robot banner without changing Coach or AMIE.

## Verified preparation artifacts

- App commit `b004d44`: atomic-board design contract, device activation/revocation design, synthetic-gate tests, and removal of an unreferenced Next-only page; 124 focused tests, `tsc --noEmit`, and production build passed.
- Bridge commit `d48a17d`: offline numeric-only first-audio latency report. Isolated Go test and synthetic sample passed.
- No atomic board tool, activation migration, Edge Function, production schema, robot configuration, or AMIE/Coach behavior was changed in this packet.

## Active external gate

Supabase development branches—including `main`—report `MIGRATIONS_FAILED`. A support ticket for project `edaigbnnofyxcfbpcvct` was submitted on November 28 requesting branch replay recovery only. Do not repair, reset, rebase, rewrite, or delete production migration history.

## Resume order after Support recovery

1. Create a no-production-data disposable branch and validate its healthy status.
2. Run synthetic Parent A/B, Child A/B, Device A/B RLS, lease, purge, activation, revoke, idempotency, and atomic-board retry tests.
3. Implement activation/revocation and atomic board operations behind Tutor-only default-off compatibility flags.
4. Measure no-tool/one-tool/multi-tool latency with the offline summary command; do not enroll outside-family devices unless promotion targets pass.

## Remaining release gates

- Synthetic branch validation.
- Activation/revocation implementation and negative tests.
- Tool-heavy p95 latency remediation.
- Counsel-approved consent/privacy text before outside-family enrollment.

# Project memory

## Product intent & audience

- Vite + React app with a Node backend; includes an officer-facing authentication/lockout system and privacy features (privacy notice, `/privacy` page, accountability tab, data-deletion endpoint).
- Has a documented "Batch" milestone workflow (Batches 1–7 complete; Batch 8 not started). `docs/FINALE_STATUS.md` is the authoritative per-batch status log.

## Brand personality & voice

- Not yet specified beyond an honest, factual tone in status docs.

## Visual design & UX direction

- No design/UX decisions recorded yet.
- Known untested surfaces: privacy notice, `/privacy` page, accountability tab — verified only by build/typecheck/code review, not browser click-through.

## Decisions, constraints & rationale

- Login rate limit: production capped at 10/min; test environment uses `LOGIN_LIMIT_PER_MIN=100` to avoid officer-auth lockout-test collisions. Do not raise the production limit.
- Password hashing: runtime probe for scrypt (Node preview build lacks it) with fallback to salted SHA-256 using algorithm-prefixed hashes; pre-existing Batch 4 hashes remain verifiable.
- String sanitizer strips control characters (validator bug fixed and test-covered).
- Known held-out test miss: "Mount Road" case fails pre-existing and documented — treat as accepted, not a regression.
- Test suite totals: 373 checks across ~13 suites (officer-auth 37, batch7 30, mentor-sheet 11, queue 22, geo 30, P0 11, P2 40, P3 29, batch3 29, batch5 49, commands 62, handsfree 26, smoke 19, extractor 32, offscript 61, held-out 29/30).
- Build: production bundle ~277 kB (83 kB gzip); typecheck 0 errors; lint 0 errors, 3 pre-existing warnings.
- Docs corruption incident: a past edit duplicated sections and destroyed the Batch 5 heading in FINALE_STATUS.md — restored. Be careful with edits to that file; verify structure after edits.
- Retention purge runs on a timer and is untested; voice features script-tested only (no real microphone testing).

## Open questions & assumptions

- Whether login limits or hashing fallback need hardening for deployment (scrypt fallback is SHA-256 — assume acceptable for now).
- Batch 8 scope is undefined and intentionally not started.
- Browser-level UX testing still pending for privacy/accountability surfaces.
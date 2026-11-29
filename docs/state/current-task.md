# Current task

## Status

Complete: integrated Project Starter repos now refresh agent orientation automatically when a supported provider session opens.

- Owner: Codex
- Plan: `docs/plans/completed/auto-session-onboarding.md`

## Decisions

- Provider SessionStart hooks refresh generic context; the agent still runs task-aware start after the request arrives.
- Hook startup is additive, bounded, and fail-open; no prompt or transcript data is read.
- Existing projects stay untouched until a one-time, explicit onboarding integration.

## Completed work and verification

- Added a provider-neutral session-start helper and hooks for Codex, Claude Code, and local Cursor.
- Preserved existing Impeccable hooks and added fail-open tests for the provider response shapes.
- Updated automation and adoption documentation, provider capability inventory, architecture, manifest, README, and readiness report.
- Initial full check exposed a hardening-fixture copy omission; the fixture now includes the new helper.
- `python3 -m json.tool` validated all provider hook manifests; `git diff --check` passed.
- `./scripts/project check` and the final `./scripts/project release-check` passed, including automation, presentation, design, hardening, and catch-up fixtures.
- The report identifies that live provider-runtime and real-adopter smoke tests remain unverified; no outcome or token-cost gains are claimed.
- `./scripts/project finish` passed and generated the automatic snapshot and handoff; the required sanitized task snapshot was saved to the shared vault after the sandbox blocked the initial write.

## Open work

- No implementation or verification work remains.

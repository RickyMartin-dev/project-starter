# Plan: Automatic session startup and safe first-time onboarding

- Owner: Codex
- Created: 2026-11-28
- Status: completed
- Scope: Automatically refresh generic project context in supported provider sessions and clarify the safe first-time integration boundary.

## Goal

Codex, Claude Code, and local Cursor sessions refresh Project Starter context automatically after provider hooks are enabled, while substantive tasks retain task-specific history retrieval and existing-project adoption stays additive and explicit.

## Non-goals

- Silently modifying a project that has not yet integrated Project Starter.
- Bypassing provider hook trust prompts or replacing existing hooks.

## Assumptions and decisions needed

- SessionStart runs before a new task prompt, so it refreshes generic orientation; task-aware `start --task` remains part of the shared contract.
- Hook failures must not block the agent session.
- Cursor cloud agents may defer `sessionStart` until writable setup; shared instructions remain the fallback.

## Steps

- [x] Add one provider-neutral, local-only session startup helper.
- [x] Wire supported Codex, Claude Code, and Cursor session-start hooks without replacing design hooks.
- [x] Document task-aware startup, provider trust, cloud behavior, and first-time adoption limits.
- [x] Add regression checks for provider formats, startup output, and fail-open behavior.
- [x] Update the machine-readable starter contract and user-facing setup guide.

## Acceptance criteria

- [x] Supported local sessions refresh ignored context and supply a bounded read-first reminder.
- [x] Existing provider hooks remain present and are not bypassed.
- [x] Hook errors return an actionable reminder while the session continues.
- [x] An unintegrated repository remains unchanged until explicitly onboarded.

## Verification

```bash
./scripts/project check
./scripts/project release-check
```

## Risks and recovery

- Provider hook schemas can change; provider configs and shared helper are covered by local automation checks and can be removed independently.
- Provider trust and Cursor cloud timing are documented; the always-loaded repository contract is the fallback.

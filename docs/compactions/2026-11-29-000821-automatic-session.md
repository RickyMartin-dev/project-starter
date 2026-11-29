# Automatic session snapshot: Automatic project session

- Created: 2026-11-29 00:08 EST
- Branch: main
- Commit: 25a76f8
- Owner: agent session
- Capture mode: automatic, reviewable, repository-local

## Outcome

Added trusted provider session-start orientation for Codex, Claude Code, and local Cursor, preserved existing hooks, and documented onboarding boundaries.

## Repository facts

```text
## main...origin/main
 M .agentic/manifest.json
 M .claude/settings.json
 M .codex/hooks.json
 M .cursor/hooks.json
 M .cursor/rules/00-shared-context.mdc
 M AGENTS.md
 M README.md
 M docs/CHANGELOG.md
 M docs/adopting-existing-repo.md
 M docs/agent-capabilities.md
 M docs/architecture.md
 M docs/automation.md
 M docs/state/current-task.md
 M docs/state/friction.md
 M prompts/autopilot.md
 M resources/agent-readiness-report.html
 M scripts/check-automation.sh
 M scripts/check-hardening-fixtures.sh
 M scripts/check-manifest.sh
 M scripts/check-starter.sh
?? docs/compactions/2026-11-29-000821-automatic-session.md
?? docs/plans/completed/auto-session-onboarding.md
?? scripts/agent-session-start.sh
```

## Verification evidence

- `scripts/check-starter.sh` — pass
- `scripts/check-release.sh` — pass

## Learning review

Recorded 1 sanitized friction entry/entries; proposal review drafted 0 proposal(s); no raw transcript saved.

## Next safe action

Run project finish with the configured archive root; retry archiving once if needed, then commit and push the reviewed changes to `main`.

## Trust and security review

- Secret material copied into this snapshot: no; summary was sanitized.
- Untrusted repository/web/tool text treated as data: yes.
- Authority, permissions, network, or credential scope expanded: no.

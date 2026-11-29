# Plan: Full repository hardening and release readiness

- Owner: Codex
- Created: 2026-11-28
- Status: complete
- Scope: Close evidence-backed shell, Git, path, archival, and agent-onboarding safety gaps without changing the starter's low-setup workflow.

## Goal

Make repository commands safe around contributor-controlled Git configuration, symlinked local state, malformed hook payloads, tracked agent configuration, and paths with shell or control characters. Preserve existing onboarding, learning, archive, and framework update behavior.

## Non-goals

- Add dependencies, hosted services, or global agent configuration.
- Change project-learning policy, framework freshness cadence, or permissions.
- Rewrite unrelated documentation or product behavior.

## Assumptions and decisions

- Tracked `.codex/` files are shared project policy and should be content-scanned; ignored and untracked local Codex state remains excluded.
- A symlinked state/output path is unsafe for repository-owned writes and should fail before side effects.
- Git status should disable the repository-configured fsmonitor hook during orientation and snapshot creation.
- Optional archive input is bounded and archive writes must not follow symlinked paths.

## Steps

- [x] Review command, hook, onboarding, migration, archive, security, and release boundaries.
- [x] Harden secret scanning and remove shell-string interpolation from fixture helpers.
- [x] Guard Git status, local state, generated outputs, archive writes, and hook input, including symlinks hidden by `..` path components.
- [x] Add focused regression fixtures and update security guidance.
- [x] Run the final project and release gates, review the final diff, and finish the task snapshot.
- [x] Push the verified changes and confirm `main` is current.

## Acceptance criteria

- [x] Tracked Codex configuration is scanned, symlinks are scanned as link text, and local Codex state remains excluded.
- [x] Start, finish, output generation, and archive operations reject symlink escapes before writing.
- [x] Project status/snapshot paths do not execute configured fsmonitor hooks.
- [x] Catch-up JSON normalizes control characters and archive hook input has a fixed size bound.
- [x] Archive-root checks preserve path components until symlinks are checked, normalize only macOS `/tmp` and `/var` aliases, and guard warning-marker deletion after success.
- [x] All documented local checks pass.
- [x] The final pushed branch is current at `d244cd7`.

## Verification

```bash
bash -n scripts/project scripts/check-secrets.sh scripts/check-hardening-fixtures.sh scripts/check-automation.sh scripts/check-snapshot-archive.sh scripts/check-catchup.sh
python3 -m py_compile scripts/archive_snapshot.py
./scripts/check-hardening-fixtures.sh
./scripts/check-snapshot-archive.sh
./scripts/check-catchup.sh
./scripts/check-automation.sh
./scripts/project check
./scripts/project release-check
./scripts/check-design.sh
./scripts/check-presentation.sh
.agents/skills/impeccable/scripts/impeccable detect resources/agent-readiness-report.html --json
git diff --check
```

`./scripts/project finish` also reran the full starter and release gates successfully and created the automatic snapshot and handoff. The required sanitized archive snapshot was saved after one retry with the authorized local vault permission. A separate Codex Security scan remains unfinalized against the pre-hardening `05e6f7f` snapshot and is not counted as a passing gate; this pass relies on source review and deterministic release fixtures.

## Risks and recovery

- The checks are local deterministic guards, not a substitute for application-specific dependency or runtime security review when this starter is adopted.
- Revert the hardening commit if a supported workflow breaks; the regression fixtures identify each changed boundary.

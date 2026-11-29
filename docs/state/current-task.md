# Current task

## Status

Complete: full repository hardening and release readiness for the Project Starter agent harness.

- Owner: Codex
- Plan: `docs/plans/completed/repo-hardening.md`

## Decisions

- Treat tracked `.codex/` configuration as shared code and keep ignored or untracked local Codex state out of content scans.
- Reject symlinked local state and generated output paths before writes.
- Suppress repository-configured fsmonitor hooks on status calls used for orientation and archival.
- Bound archive hook JSON and use unique atomic temporary files.

## Completed work and verification

- Hardened secret scanning, project output paths, archive operations, and catch-up JSON control-character handling.
- Added regression coverage for hostile paths, tracked Codex config, symlink escapes, fsmonitor hooks, and oversized hook input.
- Passed targeted syntax, hardening, archive, catch-up, and automation checks.
- `./scripts/project check` passed all contract, security, memory, archive, adapter, design, onboarding, and automation checks.
- Rejected symlinked archive roots before writes and added a regression fixture; macOS `/tmp` and `/var` aliases are normalized narrowly so standard temp paths remain usable.
- Guarded successful archive cleanup from unlinking a warning marker through symlinked local state; the fixture now covers both failed and successful archive paths.
- Preserve `..` components while checking archive paths so they cannot lexically normalize away a symlink; added a nested symlink fixture.
- Corrected the secret-scan fallback documentation to distinguish allowlist exclusions from local-state exclusions.
- Targeted snapshot archive, shell syntax, Python compilation, and whitespace checks pass after the final path-normalization change.
- `./scripts/project finish` passed its full starter and release gates, generated the automatic snapshot and handoff, and reported `automatic finish passed`.
- The first optional-vault write was blocked by the sandbox; the one authorized retry succeeded and printed `snapshot archived`.
- `.agent-state/second-brain-archive-warning.md` is absent after the successful retry.

## Open work

- No implementation work remains. The hardening and task-closeout commits are pushed to `main`; begin new projects with `./scripts/project start` or existing-project adoption with `./scripts/project catchup --target PATH` followed by `prompts/catchup.md`.

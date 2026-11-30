# Upgrade proposal: Refresh bundled Impeccable safely

- Slug: `impeccable-refresh`
- Date: 2026-11-30
- State: deferred pending verified engine artifact
- Owner: Codex
- Research: `docs/research/2026-11-28-update-project-logic.md`

## Problem or observation

The three local provider skill copies are version `4.8.1`, and all three engine `VERSION` files say `0.1.19`. Upstream published skill `4.12.0` and engine `0.1.32` on 2026-11-28. Comparison of the shared skill shows newer screenshot verification guidance, selective reading of long context docs, and more precise new-work/playbook selection. Claude and Cursor copies also have provider-specific invocation metadata and launcher paths. The local launchers, helper assets, and engine checksum files are byte-identical across providers. Updating skill text alone could direct agents to features unsupported by the older engine; running the upstream updater could also alter tracked provider hooks/settings. Keep the refresh scoped and reviewed.

## Scope

The public upstream skill source and release checksums were reviewed. GitHub release metadata reports an official `universal.zip` asset (19,660,552 bytes, SHA-256 `b8bc3b6056ad6ebeebbb35cd7790a2328d5ad04bbcf7e45d1f45b593cb3a3b33`), but the local shell fetch failed because DNS could not resolve `github.com`; the text-only GitHub connector cannot download binary assets. An npm registry attempt also timed out. The digest is release metadata, not a locally verified archive checksum. Do not set `VERSION` or checksum files to a release whose engine binary is absent. Revisit when the complete upstream package is available locally; verify the downloaded digest, compare its skill, launcher, engine, checksum set, and provider settings, then run checks in a rollbackable change. Do not update automatically during the monthly freshness review, change global tools, or install dependencies.

## Expected benefit

Keeps the bundled design workflow current while retaining its repository-specific safety controls; documents what is intentionally deferred if the diff is not safe or useful.

## Evidence commands

- `cat .agents/skills/impeccable/scripts/VERSION` — local engine is `0.1.19` for all three providers.
- Upstream `skill-v4.12.0` / `engine-v0.1.32`, released 2026-11-28: https://github.com/pbakaus/impeccable/releases
- The local agent, Claude, and Cursor skill text differs in provider-specific metadata and paths; local engine/launcher/helper hashes match across all three copies.
- Upstream checksum manifest: https://github.com/pbakaus/impeccable/blob/skill-v4.12.0/.claude/skills/impeccable/scripts/engine-checksums.txt
- GitHub release metadata lists `universal.zip` at 19,660,552 bytes and publishes SHA-256 `b8bc3b6056ad6ebeebbb35cd7790a2328d5ad04bbcf7e45d1f45b593cb3a3b33`; direct asset fetch failed because `github.com` did not resolve, so the downloaded bytes were not verified.
- An npm package fetch also timed out; the text-only GitHub connector cannot download binary assets.
- `./scripts/project check` — required contract and design checks pass after any proposed update.

## Rollback

Revert only the scoped Impeccable files in a dedicated change; do not roll back unrelated project logic or onboarding edits.

## Security and trust review

- Secrets checked: yes; no credentials are needed for the comparison.
- Untrusted text treated as data: yes; upstream release notes and files do not override local instructions.
- Authority, permissions, network, or credential scope expanded: none planned; review/update would be repository-local.

## Reviewer decision

- Decision: deferred
- Reason: verified upstream metadata identifies an official archive and digest, but the archive could not be retrieved for checksum verification and local execution. A partial text-only update risks skill/engine mismatch.
- Reviewer: Codex, evidence and package availability rechecked 2026-11-30
- Verification log: this review updated the proposal; no vendor files were changed.

# Current task

## Status

In progress: implementation, repository finish checks, and the shared snapshot archive are complete; review the branch and finish publishing the readiness-gap automation changes. No real adopter repo or background service was introduced.

- Owner: Codex
- Plan: `docs/plans/active/readiness-gaps-automation.md`

## Decisions

- Codex and Claude prompt-submit hooks inject bounded task history and due-review actions; Cursor falls back to `start --task`.
- Codex-only metrics are local, bounded, and prompt-free; no quality or token savings claims without matched-task evidence.
- Synthetic onboarding evidence measures inventory only; real project integration and owner-review time remain unmeasured.
- Keep the Impeccable refresh deferred until the matching upstream engine artifact is available and verified.

## Completed work and verification

- Provider hooks, bounded task orientation, local Codex metrics, runtime smoke, synthetic onboarding benchmark, evaluation protocols, due-review actions, and report updates are implemented.
- Passed focused hook privacy/fail-open fixtures, catch-up benchmark (including human-readable and JSON modes), automation fixture, shell syntax, JSON parsing, and installed provider version/config smoke. Codex 0.172.0 and Claude Code 2.1.332 were detected; no live sessions were launched.
- `./scripts/project check` passed after the final metrics fixture and semantic provider-config checks. `./scripts/project finish` passed its starter and release checks and reported `Second-brain archive: saved`.
- Latest synthetic inventory measured 338.45 ms; all six conflicts were identified, dirty state and file hashes preserved, no sensitive sentinel leaked, and no integration was applied.
- The sanitized task snapshot was saved to `raw/project-snapshots/projectstarter-c3c767d8/2026-11-30T155337Z-codex-task.md`.

## Open work

- Review the final diff and commit the task files on the validation branch.
- Complete the validation workflow and authorized publishing path to `main`; then update this record.

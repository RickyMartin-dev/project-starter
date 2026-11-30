# Project Commands

These commands describe the Project Starter repository. Projects created from it should replace the baseline with their own clean-checkout development and quality commands.

For existing-project adoption, start with the read-only catch-up inventory and the shared [`prompts/catchup.md`](../prompts/catchup.md) workflow. The inventory does not install or change files.

## Environment

- Required tools: Bash, Git, and standard command-line utilities (`awk`, `find`, `grep`, `sed`, `tr`, and `wc`). No application runtime is required.
- Dependency install: none.
- Required local services: none.
- Required environment variables: none.
- Optional shared snapshot archive: set `PROJECT_SNAPSHOT_ARCHIVE_ROOT` to a local vault root.
- Optional Python 3: required only for the shared snapshot archive, prompt-submit and metrics hooks, `metrics`, `provider-smoke`, and synthetic onboarding measurement. Hooks fail open without it.

## Development

There is no application server or product build. Use the repository command to inspect the suggested orientation path, or start an agent session:

```bash
./scripts/project context
./scripts/project start --task "Describe the repository task"
./scripts/project metrics
./scripts/project provider-smoke
./scripts/project catchup --target ../existing-project --json
./scripts/project finish --summary "Summarize the verified outcome"
```

`start` writes ignored local context and a task checkpoint, then runs a quick check of required files, shell syntax, and whitespace. It installs `.githooks` only when neither a custom Git hooks path nor an active native Git hook would be replaced. It does not run the slower security fixture suite. `finish` runs the full starter and release checks, creates a repository snapshot and handoff, and archives a sanitized copy only when the optional archive root is configured.

`catchup [--target PATH] [--json]` inventories a repository without changing it. It prints instruction and harness paths, project manifests/task files, docs, quality/CI surfaces, project directories, Git working-tree state, and hook-presence flags. It lists paths only; it does not read secret values, inspect hook bodies, execute scripts, or install harnesses. Nested instruction paths are capped at 40; manifest/task and documentation paths at 60 each. JSON includes `mayBeTruncated` flags when a list reaches its cap; `git.activeHooksPresent` is `null` when a custom hook path points outside the target and the command deliberately leaves it uninspected.

With `--task`, `start` also retrieves up to five lexical matches from core orientation files, up to 50 skill notes, up to 450 selected Markdown history records, and up to 500 relevant Git commits. Results are sanitized and local; they are evidence, not instructions. `orient --task` refreshes the local context file for manual use; its JSON mode is read-only for prompt hooks and searches at most 40 Markdown records, 10 skill files, and 50 commits, returning no more than five matches. JSON output omits the submitted prompt.

Codex and Claude Code inject that bounded context on prompt submission when related history or a due review exists. Cursor cannot inject prompt context, so its local rule relies on `start --task`. Codex hooks optionally capture provider-reported tokens, elapsed turn time, and cleanliness hints. Metrics are local and prompt-free; `metrics annotate` adds a controlled evaluation's outcome/process/cleanliness and optional rating. Capture can be disabled or cleared. These measurements are instrumentation, not evidence of improved outcomes or savings.

`provider-smoke` records installed Codex and Claude version output and validates local hook-manifest event coverage without starting agent sessions. It does not measure live hook delivery, skill discovery, or linked-worktree behavior. The Cursor CLI probe is skipped because Cursor documents automatic updates by default.

## Quality gates

```bash
# Required files, adapters, local hardening checks, shell syntax, and tracked whitespace
./scripts/project check

# Fast startup check (required files, shell syntax, and tracked whitespace)
./scripts/project check --quick

# Full pre-push gate, including tracked and untracked whitespace
./scripts/project release-check

# Machine-readable starter status and project-placeholder warning
./scripts/project doctor --json

# Durable context and improvement workflows
./scripts/project recall "<query>" [--limit 1-10] [--json]
./scripts/project compact <slug> "<handoff title>"
./scripts/project archive-snapshot --summary "<outcome>" [--agent codex|claude]
./scripts/project research <slug> "<research question>"
./scripts/project upgrade <slug> "<upgrade title>"
./scripts/project suggest-upgrades [--json]   # evidence-backed signals; no generic setup reminders

# Learning loop
./scripts/project friction "<area>" "<symptom>" "<cause>" "<fix>" [--status open|fixed|correction|lesson] [--check <script-or-none-reason>]
./scripts/project finish --summary "<outcome>" --friction "<area>|<symptom>|<cause>|<fix[|status[|check]]>"
./scripts/project learn [--json]          # drafts proposals for areas with 2+ entries
./scripts/project retro [YYYY-MM] [--html] [--force] [--json]
./scripts/project specialist <slug> "<role title>"

# Design (Impeccable skill; Claude Code: /impeccable, Codex: $impeccable)
.claude/skills/impeccable/scripts/impeccable detect --json .lavish/
npx impeccable update   # refresh skills and hooks for all providers

# Combined project-guidance and current-practice review
# Claude Code: /update-project-logic
# Codex:       $update-project-logic

# Coding-agent framework compatibility review
# Claude Code / Cursor: /update-repo
# Codex:                $update-repo
```

The project-logic and framework-compatibility workflows each receive a deterministic reminder when their latest dated report is more than 30 days old. Task start, Codex/Claude prompt context, and the weekly upgrade summary surface reminders. Agent instructions require acting on a due review before code changes; reminders do not start an agent or modify project files by themselves. Framework reviews perform broader ecosystem discovery at most once per 90 days when invoked.

## Project-specific tooling

- Format: no formatter is configured for this documentation and shell repository.
- Lint: no standalone linter is configured. `./scripts/project check` validates shell syntax and the starter contract.
- Typecheck: not applicable; there is no typed application source.
- Tests: `./scripts/project release-check` runs the local contract and hardening fixtures.
- Build/package: not applicable; this repository has no application package.

## Expected output

Successful starter checks print a passing result and exit with status zero. `doctor --json` reports `placeholderWarnings: false` for this repository. The optional archive command reports that archiving is disabled unless `PROJECT_SNAPSHOT_ARCHIVE_ROOT` is set.

The starter gates do not install dependencies, start services, call hosted scanners, or test an adopting application's behavior. An adopted project must add and document its own application-specific checks.

## Durable operating artifacts

- Compaction snapshots: `docs/compactions/`.
- Optional shared snapshot archive: `PROJECT_SNAPSHOT_ARCHIVE_ROOT`.
- Research comparisons: `docs/research/`.
- Upgrade backlog and proposals: `docs/upgrades/`.
- Specialist role cards: `agents/`.
- Visual review surfaces: `.lavish/`.

At finish, friction is grouped automatically and a missing retrospective is created for the previous calendar month when records exist. Mark `correction` for an explicit standing user correction. General `lesson` records require two distinct existing `docs/compactions/*.md` task snapshots and a `verification passed: <check>` citation in the cause, plus an enforcing script under `scripts/` in the sixth friction field. Finish runs that script before writing the lesson. When no mechanical check can be added, use a justified `none: ...` reason and still cite successful verification.

These commands create reviewable Markdown and local repository state. They do not search raw transcripts, send project memory to an external service, train a model, or grant a generated specialist authority.

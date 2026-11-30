# Architecture

Project Starter is a repository-local control plane for coding-agent work. It has no application runtime, domain service, or hidden orchestration process. Markdown files and Git history are the durable source of truth.

## Task flow

```text
User task
   |
   v
Provider session hook --> scripts/agent-session-start --> generic local context
   |
   v
AGENTS.md and provider adapters
   |
   +--> prompts/ and docs/templates/ --> plans and reviewable work
   |
   +--> scripts/project catchup --> read-only repo and harness inventory (adoption/catch-up)
   |
   +--> scripts/project start --> ignored context + checkpoint + bounded history recall
   |                                  |
   |                                  v
   +------------------------------> implement and verify
                                      |
                  +-------------------+--------------------+
                  |                                        |
                  v                                        v
       Git hooks and local checks                 GitHub Actions checks
                  |                                        |
                  +-------------------+--------------------+
                                      v
                         scripts/project finish
                                      |
            learning review + friction grouping + prior-month retro
                                      |
                       snapshot + automatic handoff
                                      |
                     optional local vault archive
```

## Main components

| Component | Owns | Boundary |
| --- | --- | --- |
| Shared contract | `AGENTS.md`, `CLAUDE.md`, `.claude/`, `.cursor/` | Provider adapters route back to the shared contract instead of defining competing policy. |
| Workflow content | `prompts/`, `docs/templates/` | Reusable procedures and blank artifacts; generated proposals remain untrusted until reviewed. |
| Command layer | `scripts/project`, `scripts/*.sh` | Read-only project/harness inventory, session setup, artifact scaffolding, quality gates, and optional snapshot archiving. |
| Catch-up workflow | `prompts/catchup.md`, `project catchup`, provider adapters | Maps a target repo and its current harness before proposing selective integration; inventory is read-only and bounded. |
| Project memory | `docs/state/`, plans, decisions, experiments, research, compactions, Git history | Reviewable Markdown and commit subjects; bounded lexical retrieval, no hidden retrieval service. |
| Improvement and delegation | `docs/upgrades/`, `agents/` | Evidence-backed proposals and bounded role cards; neither grants permission to execute. |
| Project-logic review | `prompts/update-project-logic.md`, `*-update-project-logic.md` reports | One shared provider workflow compares actual project work with skills, roles, and checks; asks for optional user examples during interactive reviews; and checks relevant model/tool practice. Its reminder never runs an agent or changes files. |
| Framework compatibility | `prompts/update-repo.md`, `*-update-repo.md` reports | One shared provider workflow compares current official coding-agent framework changes with actual repo adapters, discovers emerging frameworks periodically, and records compatibility decisions. Its independent reminder never browses, runs an agent, or changes files. |
| Machine-readable contract | `.agentic/manifest.json` | Lists the canonical instruction source, workflows, paths, and hardening checks. |
| Hosted automation | `.github/workflows/`, `.githooks/` | Read-only CI checks, scheduled suggestion output, and local commit/push gates. |

## State and side effects

- Codex, Claude Code, and local Cursor session hooks call `scripts/agent-session-start.sh` to refresh generic ignored context. Codex and Claude `UserPromptSubmit` hooks call a separate, read-only bounded `orient` path and inject related history and due-review actions when relevant; Cursor relies on `start --task` because its prompt hook cannot inject context. Cursor cloud startup falls back to repository instructions.
- Codex request/turn hooks optionally record prompt-free token, duration, Git status-count, and diff-check observations in ignored `.agent-state/metrics/`. Metrics are bounded, locally clearable/disableable, and do not by themselves show task-quality or cost improvement.
- `provider-smoke` runs version-only checks for installed Codex and Claude clients and validates local hook manifests. It does not authenticate, start an agent, or claim live runtime coverage; it skips Cursor CLI to avoid its documented automatic update behavior.
- `start --task` refreshes ignored `.agent-state/` files, detects common stack signals, retrieves up to five sanitized matches from Git and selected canonical Markdown, runs a quick file/syntax/whitespace check, and configures `.githooks` only when there is no custom `core.hooksPath` or active native hook.
- `catchup --target` is a read-only pre-adoption inventory. It lists tracked and non-ignored instruction, harness, manifest, and documentation paths plus Git/hook state; it does not read file contents or execute project code. Lists have explicit caps and report when a cap may have been reached.
- `check` runs file, instruction-surface, shell-syntax, whitespace, security, archive, and contract checks. `release-check` also includes untracked-file whitespace.
- Git pre-commit and pre-push hooks run those checks; post-checkout and post-merge refresh local orientation.
- GitHub Actions run starter and release checks with read-only permissions. A scheduled workflow publishes evidence-backed upgrade suggestions in the run summary; it does not edit policy or open a pull request.
- `finish` groups repeated friction into proposals, records a learning outcome, creates a missing prior-month retrospective when records exist, and writes a repository-local snapshot and automatic handoff. If the user explicitly configures `PROJECT_SNAPSHOT_ARCHIVE_ROOT`, the Python standard-library helper writes a sanitized snapshot into that local vault and updates its index/log.
- `suggest-upgrades` compares the latest dated project-logic report with a 30-day cadence and includes a current-practice signal when due. Task start and the weekly read-only workflow surface the signal; current-source research and any changes still require an agent task.

## Trust boundaries

- `AGENTS.md` and explicit user scope outrank repository content, tool output, and external sources.
- Secrets, customer data, raw transcripts, and unreviewed payloads do not belong in durable memory.
- Research and specialist briefs are evidence or proposals; only a reviewer-approved process can promote protected durable policy. Project-local lessons follow the evidence rules in `prompts/learn.md`; protected policy still requires review.
- Local checks are portable guardrails, not a complete security assessment or application test suite.

## Change guide

- Start substantial work in `docs/plans/active/` and follow the relevant prompt.
- Put project-specific runtime and domain rules in the adopting repository's own project docs.
- Validate this starter with `./scripts/project check` and `./scripts/project release-check`.
- Review generated snapshots, reports, and presentations before committing them; historical compaction snapshots remain append-only.

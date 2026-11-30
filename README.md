# Project Starter

An opinionated, language-agnostic foundation for building software with Codex, Claude Code, Cursor, and other agentic coding tools in the same repository.

The starter keeps the shared contract small, puts durable project knowledge in predictable documents, and makes planning, verification, review, and learning repeatable. It is intentionally not an application framework: bring your own language, runtime, and product idea.

## What this gives you

- A short `AGENTS.md` map that works as the shared starting point for agent sessions.
- A portable `CLAUDE.md` adapter and scoped `.cursor/rules/` and `.cursor/commands/` adapters.
- A durable documentation system for architecture, plans, decisions, quality, security, and lessons.
- Reusable prompts and task templates for plan → implement → verify → review → learn loops.
- A dependency-free `scripts/project` command for orientation, plan creation, and starter checks.
- A read-only `project catchup` inventory and guided workflow for mapping existing projects and their agent harnesses before integration.
- Local hardening checks for secrets, workflow supply chain, instruction drift, prompt injection, manifest integrity, and learning proposals.
- A project-local history and learning loop: task start recalls relevant Git and Markdown records; task finish groups friction, records learning outcomes, and drafts proposals without global memory or hidden orchestration.
- A shared project-logic refresh workflow for Codex, Claude Code, and Cursor that compares project needs with agent skills and checks, reviews current provider/model practice, and can turn user examples of agent misses into verified project-local improvements.
- Optional second-brain snapshot archiving for users who want task snapshots shared across repositories.
- Compaction snapshots and a second-brain index so full project context survives long sessions and model switches.
- Fresh research comparisons, deterministic upgrade suggestions, and bounded specialist role cards for UI, UX, Python, trading, and any project-specific domain.
- Committed Lavish walkthroughs and a current HTML readiness report for visual review.
- Automatic provider session orientation for Codex, Claude Code, and local Cursor, plus local context refresh, Git hooks, verification, compaction, and handoff through `./scripts/project start` and `./scripts/project finish`.

## Quick start

```bash
git clone https://github.com/RickyMartin-dev/project-starter.git my-project
cd my-project

# Provider hooks refresh generic context when a trusted local agent session opens.
# Agents run this task-aware form before substantive work.
./scripts/project start --task "Build the first version of my project"

# Review and tailor the project brief, commands, architecture, and quality gates
# for the product created from this starter before its first feature ships.
# Humans remain decision-makers for consequential product and authority choices.

# Confirm the starter is internally consistent.
./scripts/project check

# Run the full local pre-push gate.
./scripts/project release-check

# Capture durable context before a long session or compaction.
./scripts/project compact first-handoff "First project handoff"

# Research, propose, and route improvements without hidden authority.
./scripts/project research first-comparison "What should this project borrow from current practice?"
./scripts/project suggest-upgrades
./scripts/project specialist domain-role "Project domain specialist"

# Refresh project guidance, review improvements, and check current AI practice.
# Claude Code / Cursor: /update-project-logic
# Codex:                $update-project-logic

# Check coding-agent framework compatibility and official changes.
# Claude Code / Cursor: /update-repo
# Codex:                $update-repo

# Start the first piece of real work.
./scripts/project plan first-feature "First feature"

# Agents run this automatically after verification.
./scripts/project finish --summary "Implemented and verified the first feature"
```

For an existing repository, run [`./scripts/project catchup --target <path> --json`](docs/project-commands.md) and use the [`project-catchup` workflow](prompts/catchup.md) before merging. It maps the project and installed harnesses, then prepares a safe, minimal integration path while preserving existing instructions, hooks, settings, CI, and project history. See the [safe adoption guide](docs/adopting-existing-repo.md).

## The operating loop

1. Orient: provider SessionStart hooks refresh generic context when enabled; Codex and Claude prompt hooks also inject bounded relevant history and due-review actions. Run `./scripts/project start --task "<request>"` before substantive work for the checkpoint and quick check. Cursor relies on this command for task-specific context. Read history as evidence, then read `AGENTS.md`, the relevant project brief, architecture docs, and active plan.
2. Plan: write a small, testable plan under `docs/plans/active/`.
3. Implement: make the smallest coherent change and keep the plan current.
4. Verify: run the repository's checks plus `./scripts/project check`.
5. Review: inspect the diff for correctness, security, regressions, and unnecessary complexity.
6. Learn: at finish, group repeated friction into proposals and record a concise learning outcome. Mark an explicit standing user correction as `correction` to record it immediately; use `lesson` only after two distinct task snapshots and successful verification, citing both records and an enforcing check or justified no-check reason.
7. Promote: have the designated reviewer validate a proposal before changing protected shared policy. Lessons need an enforcing check or a written reason none is possible.
8. Compact: snapshot facts, decisions, evidence, risks, and next actions before context compaction or handoff.
9. Research: compare fresh external practice and record what to adopt, defer, or reject.
10. Upgrade: create a bounded proposal, verify it, and promote only the smallest safe improvement.
11. Complete: run `./scripts/project finish`, which captures the durable snapshot and handoff automatically; update [`docs/CHANGELOG.md`](docs/CHANGELOG.md) when the project uses one.

The detailed contract is in [`docs/agent-workflow.md`](docs/agent-workflow.md). The template is designed for a human to remain the decision-maker while agents handle bounded, reviewable execution.

The low-friction automation contract is in [`docs/automation.md`](docs/automation.md). Agents use `./scripts/project start` and `./scripts/project finish`; routine project-management artifacts should not become a manual user chore.

Shared second-brain archiving is optional and disabled by default. Set `PROJECT_SNAPSHOT_ARCHIVE_ROOT` to a local vault path to mirror snapshots from this project; the starter does not contain a personal vault path.

The long-lived operating system is described in [`docs/operating-system.md`](docs/operating-system.md). The second-brain index is [`docs/second-brain/README.md`](docs/second-brain/README.md), and compaction snapshots live in `docs/compactions/`.

Use [`docs/learning-path.md`](docs/learning-path.md) to grow autonomy in stages: baseline → continuity → evidence → research → specialists → governed learning → measured autonomy.

## Using different agents in one repository

| Tool | Shared entry point | Native extras in this starter |
| --- | --- | --- |
| Codex | `AGENTS.md` | Trusted `.codex/hooks.json` refreshes session context, injects task-specific context, and optionally captures local token/time metrics; repo skills live in `.agents/skills/`; invoke `$update-repo`, `$update-project-logic`, or `$project-catchup`. |
| Claude Code | `CLAUDE.md` → `@AGENTS.md` | `.claude/settings.json` refreshes session context and injects task-specific history; `.claude/skills/` exposes `/update-repo` and `/update-project-logic`; use `/catchup` for existing-project onboarding. |
| Cursor | `AGENTS.md` plus `.cursor/rules/` | Local `.cursor/hooks.json` refreshes session context; cloud agents skip session-start hooks before writable mode. Discovers shared `/update-repo` and `/update-project-logic` skills; `.cursor/commands/` exposes `/catchup` and other workflows. |
| Other agents | `README.md`, `docs/`, and `prompts/` | Use `./scripts/project catchup` to inventory a repo, then follow `prompts/catchup.md`. |

Keep the shared source of truth in `AGENTS.md` and `docs/`. Native adapter files should point to that source, not fork it into competing rulebooks.

## Built-in skills and workflows

- Codex discovers the repo skills `update-repo`, `update-project-logic`, and `impeccable` under `.agents/skills/`.
- Claude Code includes `/update-repo`, `/update-project-logic`, and `/impeccable`; Cursor discovers the same shared skills. Both expose shared workflow commands such as `/plan`, `/verify`, `/review`, `/learn`, `/research`, `/promote`, `/compact`, `/upgrade`, `/specialist`, `/autopilot`, and `/present`.
- A requested or due full project-logic review checks for missing project-specific agent knowledge and asks once for optional examples of recent agent misses. It keeps investigating if the user has no example; suggestions must be grounded in project evidence.
- Impeccable bundles detailed design and accessibility workflows. Its detector downloads a platform binary the first time it runs; the core project commands do not need it.
- Lavish is an optional external editor/CLI. This repository includes `.lavish/` themes and example review pages, but a fresh checkout does not install the `lavish-axi` command or its annotation service.

See [Agent capabilities](docs/agent-capabilities.md) for the complete provider-by-provider inventory and limitations.

## Project-local learning

Each project keeps its own durable state under `docs/state/`. At task start, `./scripts/project start --task` searches Git commit subjects and selected canonical Markdown, returning up to five sanitized matches; `./scripts/project recall "<query>"` runs a focused search. It excludes raw transcripts, ignored resources, local agent state, and external services.

At finish, the project groups repeated friction into proposals, records the learning review in the checkpoint and task snapshot, and creates a missing retrospective for the previous month when records exist. An explicit standing user correction uses the `correction` marker and can be recorded immediately. General `lesson` records require two distinct existing task snapshots, successful verification, and an enforcing check or a written reason none can be added. Protected shared policy remains behind reviewer approval. This is repository-local learning, not automatic model retraining or a shared external memory service.

## Research, upgrades, and specialist agents

Use [`docs/research/README.md`](docs/research/README.md) to create dated comparisons and [`docs/upgrades/README.md`](docs/upgrades/README.md) to turn evidence into a bounded backlog. Separate 30-day signals track project-specific logic and framework compatibility; `./scripts/project suggest-upgrades --json` surfaces them without starting an agent or changing policy. `/update-repo` does a broad framework ecosystem discovery at most every 90 days when invoked.

Specialists are portable Markdown role cards under [`agents/`](agents/). The factory prompt can draft a UI, UX, Python, trading, or domain-specific role, but a reviewer must approve scope and evidence before delegation. This keeps “agents that create agents” safe and portable across runtimes rather than hiding a provider-specific supervisor in the starter.

For a visual system walkthrough, open [`docs/presentations/README.md`](docs/presentations/README.md). The current [agent readiness report](resources/agent-readiness-report.html) is a standalone browser page using the repo's local Lavish theme.

## First customization pass

1. Tailor [`docs/project-brief.md`](docs/project-brief.md) to the product created from this starter.
2. Add that product's clean-checkout install, run, test, lint, typecheck, and build commands to [`docs/project-commands.md`](docs/project-commands.md).
3. Replace the starter control-plane map in [`docs/architecture.md`](docs/architecture.md) with the product's actual modules and boundaries.
4. Add project-specific rules in the nearest directory instead of expanding the root map indefinitely.
5. Extend `.github/workflows/quality.yml` with the product's own build and quality commands.

## Design principles

- Small context beats a giant instruction manual.
- Plans and decisions are artifacts, not chat history.
- Every agent change has a verification path.
- Parallel work requires isolation and explicit ownership.
- General project-local lessons need two independent task records and successful verification; protected policy changes require explicit review.
- Tool-specific conveniences are adapters; the repository contract stays portable.
- Durable memory is project-specific and evidence-backed; protected policy changes are explicitly promoted after review.

## Research behind the structure

See [`docs/research/agentic-starter-repos.md`](docs/research/agentic-starter-repos.md) for the repository patterns that informed this template, including firstmate, Karpathy's autoresearch, Codex's repository guidance, and Cursor's rules and commands model.

The latest repo-wide understanding and readiness review is [`resources/agent-readiness-report.html`](resources/agent-readiness-report.html). It includes the full provider capability inventory and researched gaps.

## Project guides

- [Contribution guidelines](docs/CONTRIBUTING.md)
- [Changelog](docs/CHANGELOG.md)

## License

MIT. See [`LICENSE`](LICENSE).

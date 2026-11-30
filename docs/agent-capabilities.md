# Agent capabilities in a fresh checkout

This inventory describes files present in a fresh repository checkout. Invocation details can vary by agent version; the shared source of truth remains `AGENTS.md`, `docs/`, and `prompts/`.

## Repository skills

| Capability | Codex | Claude Code | Cursor | What it does |
| --- | --- | --- | --- | --- |
| Session orientation | `.codex/hooks.json` → `SessionStart` | `.claude/settings.json` → `SessionStart` | `.cursor/hooks.json` → local `sessionStart` | Runs `scripts/agent-session-start.sh` to refresh generic local context and provide a concise read-first reminder. Task-aware start still runs from the shared repository instructions. |
| Task orientation | `.codex/hooks.json` → `UserPromptSubmit` | `.claude/settings.json` → `UserPromptSubmit` | Shared rule + `./scripts/project start --task` | Codex and Claude inject up to five bounded history matches and due-review actions when relevant; each hook search scans at most 40 Markdown records, 10 skill files, and 50 Git commits. Cursor prompt hooks cannot inject context. The prompt is processed in memory and is not persisted by the hook. |
| Local evaluation data | Codex `PostModelRequest` + `Stop`/`Interrupt` | Not captured | Not captured | Optional local metrics contain provider-reported token fields, model, turn duration, and repository-level cleanliness hints. They never store prompt/transcript text. Use only in a matched task set; no gains are claimed without evidence. |
| Provider version smoke | `./scripts/project provider-smoke` | `./scripts/project provider-smoke` | Skipped | Version-only probes for installed Codex and Claude plus local manifest coverage. No agent session is started; Cursor CLI is skipped because it auto-updates by default. |
| Project catch-up | `.agents/skills/project-catchup/` → `$project-catchup` | `.claude/commands/catchup.md` → `/catchup` | `.cursor/commands/catchup.md` → `/catchup` | Reads a bounded inventory, maps an unfamiliar repo and its harnesses, and prepares safe integration steps from `prompts/catchup.md`. |
| Framework compatibility | `.agents/skills/update-repo/` → `$update-repo` | `.claude/skills/update-repo/` → `/update-repo` | `.agents/skills/update-repo/` → `/update-repo` | Compares official framework changes with actual repo adapters, discovers new candidates periodically, and writes a dated compatibility report. |
| Project logic refresh | `.agents/skills/update-project-logic/` → `$update-project-logic` | `.claude/skills/update-project-logic/` → `/update-project-logic` | `.agents/skills/update-project-logic/` → `/update-project-logic` | Cursor discovers Agent Skills from `.agents/skills/`; all providers route to one workflow that checks project-specific skill/role/verification gaps, reviews optional user examples of agent misses, and compares verified learning with current provider/model practice. |
| Impeccable | `.agents/skills/impeccable/` → `$impeccable` | `.claude/skills/impeccable/` → `/impeccable` | `.cursor/skills/impeccable/` → `/impeccable` | UI/design direction, audits, polish, accessibility, responsive design, and optional edit hooks. |

The Impeccable skill is bundled in all three provider directories. Its detector binary is downloaded on first use and is gitignored; core Project Starter commands do not need that binary. Claude and Cursor settings configure the design hook, so review the provider-specific hook settings before adopting them in a repository with custom settings.

Session and prompt hooks are checked into provider settings and retain the existing Impeccable hooks. Review/trust the project hooks in each provider; Codex will not run untrusted project hooks. Cursor cloud agents may skip `sessionStart` while the workspace is read-only. All providers still rely on `AGENTS.md` for the task checkpoint/quick check and fallback path.

## Shared workflow commands

Claude Code and Cursor expose shared command files and provider-native skills for:

`/autopilot` · `/catchup` · `/compact` · `/learn` · `/plan` · `/present` · `/promote` · `/research` · `/review` · `/specialist` · `/update-project-logic` · `/update-repo` · `/upgrade` · `/verify`

Each adapter points to the shared prompt under `prompts/`. Separate 30-day reminders track project-learning refreshes and framework compatibility. A compatibility review checks known framework releases monthly and performs one broad ecosystem discovery at least every 90 days when run. Codex can invoke `$project-catchup` or run `./scripts/project catchup`; other agents can follow `AGENTS.md` and the shared workflows without installing a plugin.

## Framework compatibility refresh

Use the shared workflow when framework changes are requested or the independent 30-day signal is due:

- Claude Code: `/update-repo`
- Codex: `$update-repo`
- Cursor: `/update-repo`

The workflow inventories checked-in adapter surfaces and observed local clients, compares relevant official docs/changelogs, and discovers additional coding-agent frameworks at most every 90 days. It is not a universal compatibility guarantee: a new client is supported only after its official discovery route and repository checks are confirmed. Reports are stored as `docs/research/YYYY-MM-DD-update-repo.md`. Global tools, user settings, services, credentials, and permissions are never changed by the review.

## Role cards and visual tools

- `agents/roles/` contains bounded UI, UX, Python, and trading role cards; `prompts/factory.md` and `./scripts/project specialist` help draft a project-specific role for review. These are briefs for an agent harness, not automatic permission to spawn an agent.
- `.lavish/` contains local HTML examples and a reusable theme. The `lavish-axi` CLI, annotation UI, and editor service are external and are not installed by a fresh checkout.
- `impeccable` is bundled as a repository skill; its first detector run may download a platform binary. It is separate from Lavish.

## Context and setup cost

The core operating system needs Bash, Git, and common shell tools; it installs no application runtime or service. `./scripts/project start` creates ignored local state and performs the fast file/syntax/whitespace check. `./scripts/project check` and `./scripts/project release-check` run the deeper local hardening fixtures. Python is optional for local metrics, provider version smoke, synthetic onboarding measurement, and shared snapshot archiving; hooks fail open if Python is unavailable.

Task memory is repository Markdown and Git history retrieved lexically with a fixed result bound. The system does not train or modify the coding model. It makes project evidence easier to recover and review.

# Research report: Coding-agent framework compatibility review

- Checked: 2026-11-28
- Researcher: Codex
- Status: adopted
- Last ecosystem discovery: 2026-11-28
- Next ecosystem discovery due: 2027-02-26
- Recheck trigger: 30 days after this report, a material provider change, a new harness in the repo, or a repeated adapter failure

## Question and scope

How can this repository keep its skills, instructions, hooks, and update process compatible as coding-agent frameworks change, without constant browsing, model calls, global setup, or false claims of universal support?

Reviewed the checked-in Codex, Claude Code, and Cursor adapter surfaces; locally visible CLI versions; official release notes for those products; the Agent Skills specification; and maintained interoperability catalogs for the broader ecosystem. The broad discovery pass is bounded evidence, not an exhaustive inventory of every agent product.

## Current repo and local clients

| Surface | Observed state | Compatibility note |
| --- | --- | --- |
| Codex | `codex-cli 0.172.0` | Local version matches the latest stable release in the official Nov 24 changelog. |
| Claude Code | `2.1.332` | Local version matches the official Nov 25 changelog. |
| Cursor | Version not reliably obtained in this check; `cursor --version` emitted an Electron codesign error and no usable version string. | Product/channel remains unknown for this check; do not infer from the launcher error. |
| Repo adapter inventory | `AGENTS.md`, `.agents/skills/`, `.claude/skills/`, `.claude/commands/`, `.claude/settings.json`, `.codex/hooks.json`, `.cursor/commands/`, `.cursor/skills/`, and `.cursor/hooks.json` | Native skill routes are directly checked for Codex, Claude Code, and Cursor. Other providers must be discovered and validated before native support is claimed. |

## Sources checked

- [Claude Code changelog](https://code.claude.com/docs/en/changelog) — checked 2026-11-28; 2.1.332 dated Nov 25 adds MCP-provided skills and a `PreSkillShellCommand` hook; settings naming that event can raise a startup dialog on 2.1.331 and older. This repo's `.claude/settings.json` does not configure that event.
- [ChatGPT and Codex changelog](https://learn.chatgpt.com/docs/changelog?type=codex-cli) — checked 2026-11-28; Codex CLI 0.172.0 dated Nov 24 adds optional stdio MCP server startup behavior and per-connected-app approval reviewers, and fixes resume behavior to restore saved sandbox/workspace settings. These features are not configured by this repository.
- [Cursor release notes](https://prod.cursor.com/docs/release-notes) — checked 2026-11-28; Nov 14 Cursor CLI 2026.11.14 notes strengthen protection against overwriting user edits and preserve requested working directories in sandboxed commands. The repo relies on normal collaborative-edit behavior and does not install Cursor CLI.
- [Agent Skills specification](https://agentskills.io/specification) — checked 2026-11-28; portable skills are directories with a `SKILL.md` containing YAML frontmatter and instructions; progressive disclosure supports loading detail on demand. The new skill uses this existing file contract.
- [Agent Client Protocol supported agents](https://agentclientprotocol.com/get-started/agents) — checked 2026-11-28; the maintained catalog lists dozens of agents, including current clients and providers beyond the repo's three native routes. A listing is discovery evidence, not a quality/security endorsement or proof the repo's commands are discoverable there.
- [GitHub CLI agent skills announcement](https://github.blog/changelog/2026-04-17-manage-agent-skills-with-github-cli/) — checked 2026-11-28; GitHub describes skills as portable across hosts including Codex, Claude Code, Cursor, and Gemini CLI, with provenance and pinning controls in a preview `gh skill` command. The repo does not adopt this installer: it would add a dependency and unreviewed external skills are a supply-chain risk.

## Comparison and decisions

| Need | Evidence | Decision |
| --- | --- | --- |
| Keep known framework routes current | Product docs change independently, including skills, hooks, MCP, sandboxing, and CLI behavior. | **Adopt** an on-demand `/update-repo` / `$update-repo` review that compares official sources with checked-in adapter paths and records a dated report. |
| Limit refresh cost | Repo start and weekly summary already surface deterministic signals without making external calls. | **Adopt** a separate 30-day framework signal and preserve the separate project-logic signal; neither triggers an agent, browse, question, or edit on its own. |
| Discover new providers without a frozen list | ACP and Agent Skills catalogs expose a broader, changing ecosystem than the three native adapters. | **Adopt** one bounded broad discovery at least every 90 days when `/update-repo` runs; use maintained catalogs as leads, then verify each candidate with its own official docs. |
| Prefer portable skills, but do not overclaim | Agent Skills format and multiple hosts share conventions, while command directories and hooks differ by client/version. | **Adopt** the shared skill format where confirmed; **defer** native Copilot, Gemini, ACP, or other provider adapters until their exact discovery paths and local smoke checks can be verified. |
| Apply recent vendor features automatically | Newer hooks, MCP features, and settings can be client/version-specific or unrelated to this repo. | **No change** to provider configs: current new features do not justify a repo behavior change; record the next review trigger. |

## Recommendation and implementation

Keep `/update-repo` available on demand and signal it after a valid `*-update-repo.md` report is more than 30 days old. Use no always-on scanner or fixed list of vendors. For every run, inspect frameworks evidenced by the repo or user, inspect their relevant official release sources, and do one broad ecosystem discovery only if no discovery has been recorded in the previous 90 days. Verify the client's actual command/skill paths before documenting support. Make small repo-local changes only when the evidence and an observable check justify them; otherwise record **Defer** or **No change**.

The update also adds separate report-date tracking and behavioral fixtures for project-logic and framework reviews. Existing weekly/task-start surfaces remain signal-only. No global client, permission, credential, dependency, or service was changed.

## Gaps and limits

- Codex, Claude Code, and Cursor adapter files are checked, but the repository has no live cross-version smoke-test matrix for actual client discovery, hook execution, or linked worktrees.
- Providers beyond those three can use the shared instructions and prompt manually, but native skill discovery is not claimed. Add a native adapter only after the update workflow confirms an official path and a deterministic or client-level verification method.
- The 30-day reminder cannot catch a breaking release immediately. Users can invoke `/update-repo` at any time, and meaningful harness changes or failures are additional triggers.
- Ecosystem discovery depends on the agent's available read-only web/search access when invoked; the local signal does not fetch announcements. Search coverage, source access, and vendor release transparency limit completeness.
- A framework can change between reviews, and feature names may be shared without behavior being compatible. The workflow reduces drift; it cannot guarantee all clients remain current automatically.

## Verification evidence

- `.claude/settings.json`, `.codex/hooks.json`, and `.cursor/hooks.json` checked for current provider hook usage; the new Claude event is not configured.
- `codex --version` — `codex-cli 0.172.0` (with a non-fatal shell PATH-alias warning).
- `claude --version` — `2.1.332`.
- `cursor --version` — did not produce a reliable version; recorded as unknown.
- `bash scripts/check-update-repo.sh` — PASS; provider copies, invocation routes, bounded workflow requirements, and trigger evals are checked.
- `bash scripts/check-upgrades.sh` — PASS; independent freshness boundaries, overdue/future reports, and cross-review masking are exercised.
- `./scripts/project check` — PASS; 165-file starter contract and all hardening fixtures.
- `./scripts/project release-check` — PASS; full local release gate.
- `bash -n scripts/project scripts/check-*.sh`, `git diff --check`, and Ruby YAML frontmatter parsing for both new skill entrypoints — PASS.
- Skill Creator's `quick_validate.py` could not run because PyYAML is not installed; Ruby's YAML parser confirmed the required skill frontmatter fields. `claude plugin validate` was not applicable because a skills directory is not a Claude plugin package.

## Trust and adoption review

- Secrets or credentials introduced: no.
- External instructions copied as policy: no.
- Global tools, settings, services, permissions, or network access changed: no.
- New vendor feature adopted without local evidence: no.

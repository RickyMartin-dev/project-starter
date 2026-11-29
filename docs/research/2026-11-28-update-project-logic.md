# Research report: Project Starter's self-improvement loop

- Checked: 2026-11-28
- Researcher: Codex
- Status: adopted for the repository-local review loop; provider/model updates remain evidence-led
- Recheck trigger: 30 days after this report, a major provider/model change, a meaningful harness change, or a repeated workflow failure

## Question and scope

How should Project Starter improve itself over time and stay relevant as coding agents, model families, agent skills, and engineering practices change, while remaining low-setup, low-token, and safe?

Reviewed the shared project-logic workflow, Codex/Claude/Cursor adapters, freshness suggestions, provider skill discovery, current local CLI versions, current provider model catalogs, the bundled Impeccable release, and current first-party engineering guidance. This is a dated snapshot, not a claim that every agent or model is covered or that a particular model is best.

## Current local state

| Surface | Local state on 2026-11-28 | Official comparison | Result |
| --- | --- | --- | --- |
| Codex CLI | `codex-cli 0.172.0` | `0.172.0` is the latest stable release checked; `0.174.0-alpha.9` is marked prerelease | Stable version matches; do not compare against preview as if it were stable. |
| Claude Code | `2.1.332` | `v2.1.332` is the latest release checked | Version matches. This release adds `PreSkillShellCommand`; this repository does not use inline `!` shell commands in the project-logic skill. |
| Cursor | `3.32.10`, commit `0d3b96e46ce65af82ed74bc6f14883b33e1a0590`, arm64 | Current release notes list IDE `3.31` (Nov 20) and CLI `v2026.11.17` (Nov 17) | Product/version-channel relationship is unclear; report the local value without claiming it is ahead or behind. |
| Active model | Not exposed by the repository or local CLI version output | OpenAI and Anthropic model catalogs are changing product surfaces, and can be compared when a project or session explicitly identifies the active model | Do not infer a model from a tool/version. |
| Impeccable | Local engine `0.1.19` | Upstream skill `4.11.1` and engine `0.1.31` released Nov 26 | Version gap exists; defer update until the project's safety-focused launcher and three provider copies are diffed and regression-checked. |

## Sources

- [Codex CLI releases](https://github.com/openai/codex/releases) — checked 2026-11-28; stable `0.172.0` and preview `0.174.0-alpha.9` are listed separately; local CLI matches stable.
- [Claude Code releases](https://github.com/anthropics/claude-code/releases) — checked 2026-11-28; `v2.1.332` was released Nov 25 and adds `PreSkillShellCommand`; the skill does not rely on inline shell interpolation.
- [Cursor Agent Skills](https://cursor.com/docs/skills) — checked 2026-11-28; Cursor automatically discovers project skills in `.agents/skills/`, makes them available to Agent, and supports slash invocation. This supports one shared skill instead of a copied `.cursor/commands/update-project-logic.md` adapter.
- [Cursor release notes](https://prod.cursor.com/docs/release-notes) — checked 2026-11-28; IDE and CLI notes are published as separate products. The local version string does not map clearly to the newest listed IDE/CLI entry.
- [OpenAI model catalog](https://developers.openai.com/api/docs/models) — checked 2026-11-28; the catalog lists GPT-6.2 Astra/Sol and GPT-6 Luna. This does not identify the model used in this session.
- [Anthropic model catalog](https://platform.claude.com/docs/en/models/overview) — checked 2026-11-28; the current lineup lists Claude Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5. This does not identify the model used in this session.
- [Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) — checked 2026-11-28; recommends concise skill descriptions, progressive disclosure, and revisiting accumulated instructions as model behavior changes.
- [Harness engineering](https://openai.com/index/harness-engineering/) — published Feb 11, 2026; stresses repository legibility, repository knowledge as system of record, mechanically enforced invariants, and regular cleanup.
- [OpenAI research acceleration: the jagged frontier](https://openai.com/index/research-acceleration-jagged-frontier/) — checked 2026-11-28; coding-agent effectiveness varies by task, so project checks and human review remain necessary.
- [Impeccable skill 4.11.1](https://github.com/pbakaus/impeccable/releases/tag/skill-v4.11.1) and [engine 0.1.31](https://github.com/pbakaus/impeccable/releases/tag/engine-v0.1.31) — checked 2026-11-28; upstream releases are newer than the local engine bundled here.

## Comparison and decisions

| Need | Evidence | Project implication | Decision |
| --- | --- | --- | --- |
| Stay aware of provider and model changes | Provider CLIs, model catalogs, skill formats, and agent practices change independently. | A monthly review reminder plus explicit triggers after harness changes or repeated failures gives a bounded opportunity to check current primary sources. | **Adopt** the deterministic 30-day reminder and shared on-demand review; never auto-run a model or mutate policy. |
| Notice project-specific agent knowledge gaps | A project's needed capabilities are visible in its product context, architecture, recurring tasks, quality rules, roles, skills, and failure records. | A full review can compare that evidence with available agent guidance and ask the owner for an optional recent underperformance example. | **Adopt** a bounded capability review and one optional user question; diagnose examples before changing project guidance or adding a skill. |
| Keep setup and token costs low | Current first-party guidance favors short skill entrypoints and on-demand context. | Keep one shared prompt and short provider skill adapters; load detailed research method only when needed. | **Adopt** progressive disclosure and provider contract checks. |
| Support Cursor without provider drift | Cursor officially reads `.agents/skills/` project skills and allows slash invocation. | The shared project-logic skill can be exposed to Codex, Claude Code, and Cursor without a separate copied command file. | **Adopt** `.agents/skills/update-project-logic/SKILL.md` as Cursor's skill source; correct docs and test the route. |
| Make Project Starter improve itself | The repository already has plans, research, upgrade signals, fixture checks, and finish/handoff workflows. | Run those same paths on changes to the starter's own prompts, instructions, scripts, hooks, adapters, and manifest; update linked docs/evals and keep protected policy reviewed. | **Adopt** explicit dogfooding guidance. |
| Make model quality measurable | This repository has small skill trigger/behavior cases but no provider-independent eval runner or usage data. | Building a hosted or local model-eval platform would add setup, credentials, token cost, and a new maintenance system without evidence it is needed. | **Defer** automated model eval infrastructure; continue adding concise cases for actual workflow failures. |
| Update the bundled design skill | Upstream is newer, but local launcher and provider copies include project-specific safety behavior. | Updating from upstream could overwrite local protections or create adapter drift. | **Defer** until a scoped three-provider diff and rollback review is approved. |

## Recommendation

Keep the project-logic refresh on demand, triggered by user request, a 30-day signal, meaningful agent-harness changes, or repeated workflow failure. The signal is deterministic and only appears in the normal task-start/weekly suggestion surfaces; those surfaces do not call a model or ask questions. In a full interactive review, compare actual project needs with its agent skills, role cards, and checks, and ask once for optional examples where agent performance missed expectations. Diagnose each example against the visible task and output before changing guidance. The review compares only relevant official sources, records exact local versions, identifies the active model only when explicitly exposed, and implements reversible repository-local improvements that fit the starter's mission.

For this repository, adopt a canonical shared project-logic prompt and let Cursor discover the existing `.agents/skills/` entrypoint. Start the 30-day clock from an existing dated review rather than creating setup work when a project has no review history. Dogfood changes through the plan, checks, docs, manifest, and handoff. Keep automatic provider/model updates, global configuration, external services, and policy promotion out of the loop. An anecdote is a lead to investigate, not a confirmed root cause; retain one-off or unresolved feedback as sanitized friction/proposal evidence and add a small eval when it reveals a repeatable workflow defect. No specific underperformance example was treated as observed in this feature request.

## Gaps and limits

- The active model/deployment is not exposed in repo state, so model-specific behavior cannot be tied to this session or evaluated against the live model.
- Cursor's installed `3.32.10` does not map cleanly to the IDE/CLI labels in its official release notes; version channel remains unknown.
- The Impeccable engine is behind upstream; a deliberate diff is still needed before updating its bundled launcher and provider copies.
- The 30-day signal provides review time, not continuous news monitoring. A change can land between scheduled reviews; meaningful harness changes and repeated workflow failures are additional triggers.
- The repository has small prompt cases but no model-level eval runner, usage telemetry, or measured adopter outcomes. That remains intentional until real failure evidence justifies the added cost.
- Research covers the tools and surfaces this starter presently uses; it is not exhaustive coverage of every coding agent, model, or security risk.

## Risks and trust review

- Secrets or credentials introduced: no.
- Untrusted repository and external text treated as evidence, not policy: yes.
- Authority, permissions, network, production behavior, or global tools expanded: no.

## Follow-up evidence

- `bash scripts/check-upgrades.sh` — freshness cases cover no-report/no-signal, a current report, the exact 30-day boundary, a 31-day-old report, and a future-dated filename.
- `bash scripts/check-project-logic-skill.sh` — Codex, Claude Code, and Cursor entrypoints route to the shared prompt.
- `./scripts/project check` and `./scripts/project release-check` — full starter and release gates.

# Upgrade system

The upgrade system keeps improvement continuous without making every agent session improvise a roadmap.

## Commands

```bash
./scripts/project suggest-upgrades
./scripts/project suggest-upgrades --json
./scripts/project upgrade improve-memory "Improve project memory recall"
```

Suggestions are deterministic signals from recorded friction, recent failures, unchecked lessons, waiting proposals, stale research, or a current AI-practice review more than 30 days old. The review signal points to the shared `update-project-logic` workflow. The command does not start an agent, call a model, or invent setup work when evidence is absent. Suggestions are not autonomous changes. A proposal must document the problem, scope, expected benefit, evidence commands, rollback, and trust review before promotion.

Use `/update-project-logic` (Claude Code or Cursor) or `$update-project-logic` (Codex) for a combined pass across current project learning, relevant agent guidance, improvement/security findings, current model/provider changes, and fresh AI-development research. It can refresh verified documentation and skill guidance; code or authority changes still follow the project's approval and upgrade process.

## Backlog states

`candidate → researched → proposed → approved → implemented → verified → archived`

Only the project owner or designated reviewer may move a proposal into `approved`. Never treat a generated suggestion as authority to add credentials, network access, broad permissions, or destructive automation.

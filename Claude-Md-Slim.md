The `claude-md-slim` plugin: audits bloated `CLAUDE.md` files and restructures them with progressive disclosure, so instructions load only when they are needed.

> New page, written from `README.md` on 2026-11-18. It has not been through `enrich`; check `plugins/claude-md-slim/skills/claude-md-slim/SKILL.md` for detail.

## Where it lives

* `plugins/claude-md-slim/skills/claude-md-slim/SKILL.md`
* `references/common-knowledge.md` (deletion criteria) and `references/extraction-targets.md` (mechanics of each destination), cited from `SKILL.md`.
* `scripts/scan.py`: per-section line counts, flags sections over 30 lines and checks the 200-line audit threshold; run on the target and again on the slimmed result.

## What it does

* Deletes common-knowledge rules the model already follows.
* Extracts sections into path-scoped `.claude/rules/` files and subdirectory `CLAUDE.md` files.
* Injects `@imports` for readability where splitting helps maintainability.
* Offloads long-form docs to Outline when an MCP server is configured.

## Workflow

**Audit → confirm → apply.** It always shows a report of proposed changes before touching the file. Triggers on prompts like "my CLAUDE.md is too long", "slim down the project instructions", or "audit CLAUDE.md for context bloat".

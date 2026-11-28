The `claude-md-slim` plugin: audits bloated `CLAUDE.md` files and restructures them with progressive disclosure, so instructions load only when they are needed.

> Written from `README.md` on 2026-11-18; enriched from `SKILL.md` and `scan.py` on 2026-11-28.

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

* **Skipping the confirm step:** only when the user says outright to proceed without it ("just do it"); then all phases run in one pass and the summary comes at the end.
* **Under 200 lines** the file is called healthy: the skill points out obvious common-knowledge deletions and stops unless asked for more.
* **Routing order** for each surviving section: hook → skill → path-scoped rule → `CLAUDE.local.md` → subdirectory `CLAUDE.md`. Only what falls through every question stays in the root file.
* **Apply moves content verbatim**, changing only heading levels and `paths:` frontmatter, then checks every original line is kept, moved or listed as deleted in the approved report.

## Gotchas

* **`@imports` save no tokens:** imported files expand at launch. They are for a readable root file; only `paths:`-scoped rules and subdirectory `CLAUDE.md` files shrink the context.
* **`.claude/rules/` files are never `@import`ed:** they load automatically, so an import loads them twice.
* **Security content is never deleted**, even when it reads like common knowledge (secret handling, never-read lists, deny policies). At most it moves to an unscoped rules file so it still loads every session.
* **Hooks are recommended, never written:** they run code, so the user owns them, and the rule stays in place until a hook exists.
* **`paths:` globs fire when Claude reads a matching file.** A rule that must hold before any file is read belongs in the root or an unscoped rules file. Globs matching no file are removed at apply.
* **Outline offload needs `mcp__outline__*` tools;** without them it falls back to `docs/` files with backticked mentions, and says why.
* **Long non-memory docs (README, CONTRIBUTING)** use the same audit → confirm → apply flow but plain links: no `@imports`, no `.claude/rules/`, since those files never load into context.

### `scan.py` quirks

* **Section counts exclude child sections:** every heading, at any level, ends the section before it, so a `##` with `###` children reports only its own lines.
* **Fences toggle on either ```` ``` ```` or `~~~`** without matching the opener, so a `~~~` line inside a ```` ``` ```` block ends the fence early and later headings inside it are counted.
* **Tokens are estimated** as characters ÷ 4, not tokenised.
* **The documented command finds it through `${CLAUDE_PLUGIN_ROOT}`,** so it runs from the installed plugin, not the target repo. `--threshold` (default 200) moves the audit line.

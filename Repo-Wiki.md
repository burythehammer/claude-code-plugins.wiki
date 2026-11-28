The `repo-wiki` skill: maintains structured per-project wikis on a chosen backend: Outline (via its MCP server), GitHub or Forgejo (both as a git wiki).

> **Status note (2026-11-19):** this repo's own wiki is the GitHub wiki, built by `repo-wiki init` on the GitHub backend. It is now maintained as the repo's `tfuk-specflow` knowledge base (see `docs/agents/knowledge-base.md`), not by `repo-wiki`.

## What it is

One skill exposing five sub-commands as `/repo-wiki <mode>`. It compiles repo knowledge into persistent wiki pages so future sessions don't re-derive it from code. Commands use abstract operations (read, list, create, edit, append, retire, search); a per-backend reference file maps each to mechanics.

## Where it lives

* `plugins/repo-wiki/skills/repo-wiki/SKILL.md`: the commands and structure rules.
* `plugins/repo-wiki/skills/repo-wiki/references/backend-outline.md`: Outline mechanics.
* `plugins/repo-wiki/skills/repo-wiki/references/backend-git-wiki.md`: GitHub and Forgejo git-wiki mechanics.

## Backends

| `backend` | Reference file | Requires |
|-----------|----------------|----------|
| `outline` (or field missing) | `backend-outline.md` | The Outline MCP server connected |
| `github`, `forgejo` | `backend-git-wiki.md` | `git`, and push access to the wiki remote |

If a prerequisite is unmet the commands stop; they never fall back to local files or invented page IDs.

## Commands

| Mode | Purpose |
|------|---------|
| `init` | Bootstrap a wiki for a repo that has none. |
| `sync` | Incremental update from commits since the log's newest entry. |
| `lint` | State-driven audit: fix stale facts, retire orphans, reconnect isolated pages. |
| `enrich` | Add non-obvious detail already in the code (failure modes, gotchas). |
| `search <query>` | Look something up; cite wiki pages, flag gaps. |

Ordering rule: run `lint` **before** `enrich`; enriching stale pages embeds errors deeper.

## Structure model

* **Home page** (named after the repo, or `Home` on a git wiki) **is the index**: a one-line description plus entity links grouped by category, plus links to schema and log. No separate Index page.
* Every page with children is a **directory page** and lists them under `## Sub-pages`; no blank parents.
* **Schema** and **Log** pages sit directly under the home page.

## How the wiki is resolved (first step of every command)

1. **Local memory fast-path:** `~/.claude/projects/<encoded-cwd>/memory/repo-wiki.md`, where `<encoded-cwd>` is the absolute CWD with every `/` → `-`. Holds the backend and its page identifiers; a missing `backend` field means Outline.
2. **Backend lookup:** ask which backend, then follow its reference file's "Resolving the wiki" section.
3. Neither found → offer `init`.

## Gotchas

* The memory file is keyed on the **working directory**, not the repo name, so two similarly-named repos get independent wikis.
* **Outline:** documents are created published; drafts and archived docs are invisible to `lint` and `search`. Bodies must not start with an H1. Orphans are archived, never hard-deleted.
* **Git wikis:** page names are flat Title-Case hyphenated files (`Auth-Flow.md`), linked as `[Auth Flow](Auth-Flow)`. One commit per command. On a public repo, pushes need approval first and the public-wiki guard applies (no private hostnames, internal URLs or secrets).
* **GitHub:** the wiki remote does not exist until a first page is saved in the web UI; `init` stops and asks for that.

How this wiki is organised, plus the conventions every page follows. This is the **meta** page: read it before adding or editing pages.

## File-structure map

The repo has **no build system, compiled code or test suite**; every artifact is a Markdown file Claude Code loads as a skill at runtime.

| Path | Purpose |
|------|---------|
| `.claude-plugin/marketplace.json` | Marketplace index: lists every plugin and its `source` path |
| `plugins/<name>/.claude-plugin/plugin.json` | Plugin manifest (name, version, author, repository, licence) |
| `plugins/<name>/skills/<skill>/SKILL.md` | The skill itself: YAML front-matter + freeform Markdown, loaded verbatim when the skill triggers |
| `plugins/<name>/skills/<skill>/references/` | Supporting docs cited from `SKILL.md`; **not** auto-loaded, `SKILL.md` must point at them |
| `CLAUDE.md` | Repo guidance for Claude Code |
| `README.md` | Human-facing overview + install instructions |
| `docs/agents/` | Agent-skill conventions: issue tracker, triage labels, code host, commit/branch/PR conventions, domain docs, knowledge base |
| `GLOSSARY.md` | Domain vocabulary |
| `docs/adr/` | Architecture decision records |

## Where things live

* **Code, branches, PRs, issues:** GitHub (`burythehammer/claude-code-plugins`).
* **This wiki:** the GitHub wiki of the same repo, a separate git repository of flat Markdown files.

## Entity-page template

Each entity page describes one component. Suggested sections:

* **What it is**: one or two sentences.
* **Where it lives**: file paths.
* **How it works**: structure, key behaviours, triggers.
* **Gotchas / non-obvious**: decisions, caveats, failure modes.
* **Sub-pages**: only if the entity has children; a `## Sub-pages` directory linking them.

## Naming

Page names are flat: no folders. Name pages with Title-Case words joined by hyphens (`Auth-Flow.md`); the home, schema and log pages are `Home`, `Schema` and `Log`. Link pages with relative links, `[Auth Flow](Auth-Flow)`. A page's child relationship is shown only by its `## Sub-pages` list.

## Public-wiki guard

The repo is public, so never write private hostnames, internal URLs, IP addresses, credentials or details copied from private systems into this wiki. Describe the behaviour generically instead.

## Log format

The [Log](Log) page is **append-only**. One row per change:

`| YYYY-MM-DD | TYPE | Summary |`

Types: `added` · `changed` · `fixed` · `removed` · `learned`. Never edit past entries; append a correction row instead. Write *why*, not just *what*.

## Source-of-truth hierarchy

When sources disagree, trust in this order:

1. **The Markdown artifacts in the repo** (`marketplace.json`, `plugin.json`, `SKILL.md`, reference files): the ground truth.
2. **`CLAUDE.md` / `README.md`**: maintained guidance, usually current but can lag.
3. **This wiki**: a compiled view; may drift.

If the wiki and a `SKILL.md` disagree, the `SKILL.md` wins; fix the wiki.

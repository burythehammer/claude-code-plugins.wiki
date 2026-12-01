How the repo is wired as a Claude Code plugin marketplace, and how the pieces fit together.

## What it is

A **plugin marketplace**: a Git repo whose `.claude-plugin/marketplace.json` indexes one or more plugins. There is no build system, compiled code or test suite. The "artifacts" are Markdown files Claude Code loads as skills at runtime.

## Where it lives

| Path | Role |
|------|------|
| `.claude-plugin/marketplace.json` | Marketplace index. `name: burythehammer-claude-code-plugins`; lists each plugin with `name`, `description`, `version`, `author`, `source`, `category` |
| `plugins/<name>/.claude-plugin/plugin.json` | Per-plugin manifest |
| `plugins/<name>/.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `gemini-extension.json` | Cross-tool manifests (Codex, Cursor, Gemini CLI) |
| `plugins/<name>/skills/<skill>/SKILL.md` | The skill loaded at runtime |

## Plugins registered

* **terraform-migration** v0.1.0 (category `development`) → `./plugins/terraform-migration`
* **repo-wiki** v0.2.1 (category `documentation`) → `./plugins/repo-wiki`
* **claude-md-slim** v0.1.0 (category `development`) → `./plugins/claude-md-slim`
* **hemingway** v0.1.0 (category `writing`) → `./plugins/hemingway`
* **openspec-corpus** v0.1.0 (category `documentation`) → `./plugins/openspec-corpus`

## Wiring

`marketplace.json` → each entry's `source` points at a plugin dir → that dir's `plugin.json` declares metadata → `skills/<skill>/SKILL.md` is the skill. The marketplace `name` becomes the **install namespace**: e.g. `terraform-migration@burythehammer-claude-code-plugins`.

## Install and test

```
/plugin marketplace add burythehammer/claude-code-plugins
/plugin install terraform-migration@burythehammer-claude-code-plugins
```

Local dev loads a plugin straight from disk, no publish:

```
claude --plugin-dir ./plugins/terraform-migration
```

## Adding a new plugin

1. Create `plugins/<name>/.claude-plugin/plugin.json` (name, version, author, repository, licence).
2. Add an entry to `marketplace.json` `plugins[]` with `"source": "./plugins/<name>"`.
3. Create at least one `skills/<skill-name>/SKILL.md`.

## Gotchas

* The marketplace `name` (`burythehammer-claude-code-plugins`) is the **install namespace**, distinct from the GitHub slug `burythehammer/claude-code-plugins` used in `/plugin marketplace add`.
* Every plugin sets `plugin.json` `repository` to `https://github.com/burythehammer/claude-code-plugins` and shares one repo.
* Licence: MIT.
* **A local-directory marketplace reads the checkout as it stands.** After a merge, pull `main` and run `/plugin marketplace update burythehammer-claude-code-plugins` before `/plugin install`, or the new plugin is "not found in marketplace".
* **`claude plugin validate .` fails on the name `claude-md-slim`**: names starting `claude-` are reserved. The marketplace still loads and installs; the rename to `memory-slim` is tracked as #42.

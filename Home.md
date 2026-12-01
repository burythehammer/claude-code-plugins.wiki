A Claude Code **plugin marketplace**: Markdown skills loaded at runtime, with no build system, compiled code or test suite. Five plugins live here: `terraform-migration`, `repo-wiki`, `claude-md-slim`, `hemingway` and `openspec-corpus`.

Code, branches, PRs, issues and this wiki all live on GitHub (`burythehammer/claude-code-plugins`).

> **Not** the separate company plugin marketplace (plugins `tfuk-prd` and `tfuk-specflow`). That is a different repo with its own wiki.

> This wiki moved to GitHub on 2026-11-19, having earlier moved from Outline to a self-hosted Forgejo wiki. Both earlier copies are frozen.

## Start here

* `GLOSSARY.md` (repo root): the domain vocabulary.
* `docs/adr/`: architecture decision records.
* Research findings: `docs/agents/conventions.md` names `docs/research`, but the repo holds none yet.

## Plugins

* [Marketplace and Packaging](Marketplace-and-Packaging): how `marketplace.json` → `plugin.json` → `SKILL.md` wire together; install and local-dev commands; how to add a plugin.
* [Terraform Migration](Terraform-Migration): the `migrate-to-plugin-framework` skill (SDK v2 → Plugin Framework).
* [Repo Wiki](Repo-Wiki): the `repo-wiki` skill (`init`/`sync`/`lint`/`enrich`/`search` over an Outline, GitHub or Forgejo wiki).
* [Claude Md Slim](Claude-Md-Slim): audit and slim down bloated `CLAUDE.md` files.
* [Hemingway](Hemingway): copy-editing for clarity, directness and economy of words.
* [Openspec Corpus](Openspec-Corpus): document what an existing app does today as OpenSpec capability specs.

## Meta

* [Schema](Schema): how this wiki is organised; file-structure map, page template, log format, source-of-truth hierarchy.
* [Log](Log): append-only changelog.

## Sub-pages

* [Marketplace and Packaging](Marketplace-and-Packaging)
* [Terraform Migration](Terraform-Migration)
* [Repo Wiki](Repo-Wiki)
* [Claude Md Slim](Claude-Md-Slim)
* [Hemingway](Hemingway)
* [Openspec Corpus](Openspec-Corpus)
* [Schema](Schema)
* [Log](Log)

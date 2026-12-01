Append-only changelog. One row per change. Format `| YYYY-MM-DD | TYPE | Summary |`. Types: `added` · `changed` · `fixed` · `removed` · `learned`. Newest entries at the bottom. Entries up to 2026-06-03 were carried over from the original Outline wiki.

| Date | Type | Summary |
|------|------|---------|
| 2026-02-18 | added | `terraform-migration` plugin created: first plugin in the marketplace (`b550f77`). |
| 2026-02-19 | changed | Restructured the `migrate-to-plugin-framework` skill around a discovery-first workflow: Phase 0 codebase discovery runs before any code is written (`33fa5fd`). |
| 2026-06-03 | added | `repo-wiki` plugin + repo `CLAUDE.md` added: second plugin (`e889e1d`). |
| 2026-06-03 | changed | repo-wiki parents made directory pages; memory round-trip fixed so the root doc is the index, with no separate Index page (`fb6f0de`). |
| 2026-06-03 | added | Wiki bootstrapped in Outline. |
| 2026-06-03 | changed | enrich: added **Migration Gotchas** and **Schema Type Mapping** sub-pages under `terraform-migration`: documented failure modes #2-#4 and the full type-mapping/diagnostics tables; corrected the `DefaultFunc` mapping (no direct `Default` equivalent, handled in `Configure()`). |
| 2026-11-18 | changed | Wiki migrated from Outline to a self-hosted Forgejo wiki, with the issue tracker moved there too (code, branches and PRs stayed on GitHub). The Outline copy was frozen and pointed at the new wiki. |
| 2026-11-18 | added | Pages for `claude-md-slim` and `hemingway` (plugins added 2026-07/08, previously undocumented here), written from `README.md`. Marketplace page now lists all four plugins. |
| 2026-11-19 | changed | Wiki and issue tracker moved to GitHub, so code, issues and wiki share one home and the wiki is public. Pages renamed to git-wiki names and relative links; `repo-wiki` now supports Outline, GitHub and Forgejo, so its page and the schema page were corrected. The Forgejo copy is archived. |
| 2026-11-28 | fixed | lint, **stale**: Marketplace and Packaging listed `repo-wiki` at v0.2.0; the 0.2.1 release bumped it. |
| 2026-11-28 | fixed | lint, **stale**: Repo Wiki's status note said `repo-wiki` maintains this wiki; it is now the repo's `tfuk-specflow` knowledge base. |
| 2026-11-28 | fixed | lint, **incomplete**: Terraform Migration's test command dropped `2>&1`, so stderr would miss the log; now matches Phase 8. |
| 2026-11-28 | fixed | lint, **incomplete**: Claude Md Slim and Hemingway listed only `SKILL.md`; added their `references/`, `scripts/scan.py` and `modes/` files. |
| 2026-11-28 | fixed | lint, **incomplete**: Schema's file map described `docs/agents/` as tracker/labels/domain only and omitted `GLOSSARY.md` and `docs/adr/`. |
| 2026-11-28 | fixed | lint, relink: Home gained a `## Start here` list pointing at `GLOSSARY.md`, `docs/adr/` and the (empty) research location, which it lacked. |
| 2026-11-28 | changed | enrich Claude Md Slim: added workflow rules, gotchas (zero-token `@imports`, security never deleted, hooks never written, glob timing) and `scan.py` quirks (child sections, mixed fences, token estimate), read from `SKILL.md` and the script. |
| 2026-11-28 | changed | enrich Hemingway: added thresholds, output shape, the standard/specialised mode split and gotchas (one mode per request, exact triggers, estimated stats). |
| 2026-12-01 | added | sync: new Openspec Corpus page for the `openspec-corpus` plugin (#39), linked from Home; packaging page lists it and gains gotchas on refreshing a local marketplace after a pull and the reserved `claude-` name failing validate (63fcf9f) |

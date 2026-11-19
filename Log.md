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

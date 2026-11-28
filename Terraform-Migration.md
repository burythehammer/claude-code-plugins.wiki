The `migrate-to-plugin-framework` skill. It migrates Terraform provider data sources and resources from `hashicorp/terraform-plugin-sdk/v2` to `hashicorp/terraform-plugin-framework`.

## Sub-pages

* [Migration Gotchas](Migration-Gotchas): the six real-world failure modes (protocol-v5 blocks, pointer deref, flatten, nil-safety, explicit `id`, `MaxItems: 1`).
* [Schema Type Mapping](Schema-Type-Mapping): full SDK v2 → Framework type, behaviour and diagnostics tables; plan-modifier / default / validator imports.

## What it is

A single skill that drives an end-to-end migration following the **conventions already present in the target provider**, falling back to bundled templates only when none exist.

## Where it lives

* `plugins/terraform-migration/skills/migrate-to-plugin-framework/SKILL.md`: the workflow (phases 0-9).
* `references/`: supporting material cited from `SKILL.md`:
  * `schema-mapping.md`: SDK v2 → Framework type-mapping table.
  * `gotchas.md`: common failure modes, referenced by number (e.g. "#1 protocol v5 blocks").
  * `data-source-template.md`: data source code template.
  * `resource-template.md`: resource code template.

## How it triggers

Auto-activates on phrases like "migrate to plugin framework", "SDK v2 to plugin framework", "migrate data source/resource". No slash command; it is a passive skill.

## Workflow shape (discovery-first)

* **0, Codebase discovery** (introduced in the `33fa5fd` refactor): find existing framework code, provider registration files, codegen/tooling, test infra, and whether a `tf5muxserver`/`tf6muxserver` mux is used.
* **1** Analyse SDK v2 source · **2** Package structure (match existing, else the 3-file pattern) · **3** Model · **4** Schema · **5** Read/CRUD · **6** Register and delete old file · **7** Iterative build · **8** Tests · **9** Docs.

## Gotchas (highlights)

Full list with code in [Migration Gotchas](Migration-Gotchas); full type mapping in [Schema Type Mapping](Schema-Type-Mapping).

* **Protocol v5 + mux (#1):** under `tf5muxserver`, SDK v2 `TypeSet`/`TypeList` with `Elem: &schema.Resource{}` MUST become **blocks**, not nested attributes.
* **`id` is always `types.String` (#5):** even if SDK v2 used `TypeInt`; declared `schema.StringAttribute{Computed: true}`. No `d.SetId()`; assign `state.ID` directly. May need a `docs/` update (Phase 9).
* **`MaxItems: 1` nested object (#6)** → `SingleNestedBlock` (model field becomes `types.Object`).
* **Behaviour conversions:** `ForceNew` → type-specific `RequiresReplace()`; static `Default` → `stringdefault.StaticString(...)`; **`DefaultFunc` → handle in `Configure()`** (no direct equivalent); `DiffSuppressFunc` → custom `planmodifier`; `CustomizeDiff` → `ModifyPlan`.

## Conventions

Build is verified iteratively with `go build ./...` then `go vet ./...` (Phase 7). Tests are **provided as a command** for the user to run (`go test ./internal/<package>/... -v 2>&1 | tee test-output.log`); the skill does not run tests itself.

SDK v2 → Plugin Framework type and behaviour mapping, distilled from `references/schema-mapping.md` (the source of truth; consult it for full import paths and examples). Parent: [Terraform Migration](Terraform-Migration).

## Scalars

| SDK v2 | Framework attribute | Model type | Note |
|--------|---------------------|------------|------|
| `TypeString` | `StringAttribute` | `types.String` | |
| `TypeBool` | `BoolAttribute` | `types.Bool` | |
| `TypeInt` | `Int64Attribute` | `types.Int64` | maps to **`Int64`, not `Int32`** |
| `TypeFloat` | `Float64Attribute` | `types.Float64` | |

## Collections

| SDK v2 | Framework | Model | Note |
|--------|-----------|-------|------|
| `TypeSet`/`TypeList`/`TypeMap` of scalars | `Set`/`List`/`MapAttribute` with `ElementType` | `types.Set`/`List`/`Map` | simple element type |
| `TypeSet` of `&schema.Resource{}` | `SetNestedBlock` in `Blocks` | `types.Set` | **block, not attribute** under v5 mux |
| `TypeList` of `&schema.Resource{}` | `ListNestedBlock` in `Blocks` | `types.List` | **block, not attribute** under v5 mux |
| either + `MaxItems: 1` | `SingleNestedBlock` in `Blocks` | `types.Object` | not `Set`/`ListNestedBlock` |

## Field behaviour: the non-obvious ones

`Optional` / `Required` / `Computed` / `Sensitive` map 1:1. The rest:

| SDK v2 | Framework | Note |
|--------|-----------|------|
| `ForceNew: true` | `stringplanmodifier.RequiresReplace()` (type-specific) | |
| `Default: "v"` (static) | `stringdefault.StaticString("v")` | **needs `Computed: true`** |
| `DefaultFunc: EnvDefaultFunc(...)` | **handle in `Configure()`** | **no direct equivalent**; distinct from static `Default` |
| `DiffSuppressFunc` | custom `planmodifier` | no direct equivalent |
| `ValidateFunc` | `Validators: []validator.String{…}` | use `terraform-plugin-framework-validators` |
| `CustomizeDiff` | `ModifyPlan` (`ResourceWithModifyPlan`) | data sources don't need it |
| `d.SetId("v")` | `state.ID = types.StringValue("v")` | no implicit `id` |
| `d.GetOk("f")` | `!state.Field.IsNull()` | check nullness instead |
| `d.Get("f").(T)` | `state.Field.ValueString()` etc. | type-safe value access |

## Diagnostics

| SDK v2 | Framework |
|--------|-----------|
| `diag.FromErr(err)` | `resp.Diagnostics.AddError("Title", err.Error())` |
| `diag.Errorf("m")` | `resp.Diagnostics.AddError("Title", "m")` |
| `diag.Diagnostic{Severity: Warning}` | `resp.Diagnostics.AddWarning("Title", "m")` |

## Helper import paths

Per-type packages (one per scalar/collection type):

* **Plan modifiers:** `…/resource/schema/stringplanmodifier` (+ `int64`, `float64`, `bool`, `set`, `list`, `map`). Common: `RequiresReplace()`, `UseStateForUnknown()`, `RequiresReplaceIfConfigured()`.
* **Defaults:** `…/resource/schema/stringdefault` (+ `bool`, `int64`, `float64`). E.g. `booldefault.StaticBool(false)` requires `Computed: true`.
* **Validators:** `terraform-plugin-framework-validators/stringvalidator` etc. E.g. `OneOf(...)`, `RegexMatches(...)`, `LengthBetween(...)`, `ConflictsWith(...)`; `setvalidator.SizeAtLeast(1)`, `listvalidator.SizeAtMost(10)`.

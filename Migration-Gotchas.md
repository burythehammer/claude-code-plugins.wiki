The six failure modes from `references/gotchas.md`, each hit during a real provider migration. This page distils the non-obvious bits; the reference file holds full code and is the source of truth. Parent: [Terraform Migration](Terraform-Migration).

## 1 · Protocol v5: nested blocks, not attributes (breaking)

With `tf5muxserver` (SDK v2 + Framework muxed), a `SetNestedAttribute` placed in `Attributes` fails **at runtime**:

```
AttributeName("some_field"): protocol version 5 cannot have Attributes
```

SDK v2 `TypeSet`/`TypeList` with `Elem: &schema.Resource{}` MUST become `SetNestedBlock`/`ListNestedBlock` in the `Blocks` map, never `*NestedAttribute`. The model struct still uses `types.Set`/`types.List` either way: block-vs-attribute is purely a schema concern. Only applies to v5 mux; pure-Framework v6 providers may use nested attributes freely.

## 2 · API pointer dereference

Go API clients often return `*string`/`*int`, but `types.StringValue()` wants concrete types, so `types.StringValue(*item.Name)`. Prefer the client's own safe-deref helpers (e.g. `StringValue(*string) string`) over a raw `*` to avoid nil panics.

## 3 · Flatten pattern for nested sets

When converting API responses into Framework nested sets:

* Return `types.SetNull(elemType)` for empty slices, **not** `types.SetValueMust(elemType, nil)`.
* Use `types.ObjectValueFrom(ctx, attrTypes, model)`: it reads `tfsdk` tags automatically, so you never hand-build a `map[string]attr.Value`.
* Define `attrTypes` as a package-level var for reuse; skip `nil` elements in the loop.

## 4 · Nil safety

* **Client check at the start of every Read/Create/Update/Delete:** if `r.client == nil`, `AddError("Provider Not Configured", …)` then `return`.
* **Slice-element check:** `if item == nil { continue }` inside every loop over an API-response slice.

## 5 · Explicit `id` attribute

SDK v2 injected an implicit `id`; the Framework does not. Declare it in **three** places or tests fail cryptically:

* **Schema:** `schema.StringAttribute{Computed: true}`
* **Model:** field `ID types.String` with tag `tfsdk:"id"`
* **Read:** `state.ID = types.StringValue(...)`. There is **no `d.SetId()`**; assign the field directly.

## 6 · `MaxItems: 1` → `SingleNestedBlock`

SDK v2 `TypeList`/`TypeSet` with `MaxItems: 1` + `Elem: &schema.Resource{}` becomes `schema.SingleNestedBlock` (not `List`/`SetNestedBlock`). The model field becomes `types.Object`, not `types.List`.

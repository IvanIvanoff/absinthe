# Plan: Reduce Memory Footprint for Large Result Sets

## Context

**Problem:** [absinthe-graphql/absinthe#1245](https://github.com/absinthe-graphql/absinthe/issues/1245) — Absinthe uses ~50x more memory than the response size when processing large lists. An 828 KB response peaks at 50+ MB RAM.

**The real-world schema from the issue:**

```elixir
object :timeseries_data_per_asset do
  field :datetime, :datetime
  field :data, list_of(:asset_data)
end

object :asset_data do
  field :asset, :string
  field :value, :float
end
```

A query returning 10,000 timeseries items, each with 100 assets, creates:

| Struct type | Count | ~Bytes each | Total |
|---|---|---|---|
| Result.Object (timeseries) | 10,000 | 80 | 0.8 MB |
| Result.Leaf (datetime) | 10,000 | 80 | 0.8 MB |
| Result.List (data) | 10,000 | 80 | 0.8 MB |
| Result.Object (asset_data) | 1,000,000 | 80 | 80 MB |
| Result.Leaf (asset) | 1,000,000 | 80 | 80 MB |
| Result.Leaf (value) | 1,000,000 | 80 | 80 MB |
| **Total** | **~3,030,000** | | **~242 MB** |

The actual payload is ~20 MB. The remaining ~222 MB is struct overhead from `emitter`, `errors: []`, `flags: %{}`, `extensions: %{}` fields that are identical across all list items.

**A scalar-only optimization would miss the point.** The 2,010,000 `Result.Leaf` structs for scalar fields *inside objects* are the dominant cost, not standalone scalar lists.

## Proposed Changes

### Optimization A: Eager Leaf Serialization (biggest impact)

**What:** When a scalar/enum field resolves with no errors and no extensions (the overwhelmingly common case for MapGet-resolved fields), serialize the value immediately in `build_result` and return a compact 3-tuple `{:serialized, field_name, serialized_value}` instead of creating a `Result.Leaf` struct.

**Why this is safe:** After MapGet resolution, `errors` is always `[]` and `extensions` is always `%{}`. The `Result.Leaf` struct that would be created serves no purpose — `walk_result` is a no-op for leaves, `propagate_null_trimming` is a no-op for leaves, and the Result phase just unwraps the value and serializes it. We're collapsing four no-op steps into zero.

**Fast-path conditions (all must be true):**
1. `errors == []` (no resolver errors)
2. `extensions == %{}` (no custom extensions)
3. Inner type (after unwrapping NonNull) is Scalar or Enum
4. Value is not nil, OR field type is not NonNull (no non-null violation possible)

When any condition fails, fall back to the current `Result.Leaf` path unchanged.

**Impact on the timeseries example:**

| What changes | Structs eliminated |
|---|---|
| datetime fields → compact tuples | 10,000 |
| asset fields → compact tuples | 1,000,000 |
| value fields → compact tuples | 1,000,000 |
| **Total** | **2,010,000** |

Compact tuple: ~24 bytes (3-element tuple). Result.Leaf: ~80 bytes.
Savings: 2,010,000 × (80 - 24) = **~107 MB** (~44% reduction).

### Optimization B: Raw Scalar/Enum Lists

**What:** When `to_result` creates a `Result.List` and the inner type (after unwrapping NonNull) is a Scalar or Enum, store the raw Elixir values directly instead of wrapping each in a `Result.Leaf`. A new `raw_type` field on `Result.List` holds the unwrapped type for serialization.

**Why this is safe:** For scalar list items, `walk_result` is a no-op per item, and `propagate_null_trimming` only checks struct patterns that raw values don't match. We add early-exit clauses so these functions skip raw lists entirely.

**Fall-back:** When inner type has NonNull wrapping AND any value is nil, fall back to the current `Result.Leaf` path (needed for null propagation to work correctly).

**Impact:** Helps with fields like `list_of(:string)`, `list_of(:integer)`. Less impactful for the original issue (which is object lists), but complements Optimization A by handling the innermost scalar list case.

### Optimization C: Clear root_value After Field Resolution

**What:** After `walk_result` resolves an object's fields, set `root_value: nil` on the `Result.Object`. The source data is no longer needed — the Result phase only reads `fields`, not `root_value`.

**Why:** For 1,000,000 asset_data items, each `root_value` is a map like `%{asset: "BTC", value: 1.5}`. After resolution, these maps are dead weight. Nilling them allows GC to reclaim the source data while the Result tree is still alive.

**Impact:** ~40 bytes × 1,000,000 items = ~40 MB freed for GC. This is a one-line change.

### Combined Impact

| | Structs | Memory overhead |
|---|---|---|
| **Before** | 3,030,000 | ~242 MB |
| **After A+B+C** | 1,020,000 structs + 2,010,000 tuples | ~130 MB + ~40 MB GC-able |
| **Savings** | | **~112 MB immediate + ~40 MB GC-able** |

## Files to Modify

### 1. `lib/absinthe/blueprint/result/list.ex`

- Add optional `raw_type` field (default `nil`) to the struct
- Update typespec: `values` can be `[term()]` when `raw_type` is set

### 2. `lib/absinthe/phase/document/execution/resolution.ex`

**`build_result/3` — Optimization A (eager serialization):**

Add a fast path before the current `to_result` pipeline:

```elixir
defp build_result(res, source, path) do
  %{value: value, definition: bp_field, extensions: extensions, schema: schema, errors: errors} = res

  full_type = Type.expand(bp_field.schema_node.type, schema)

  # Fast path: scalar/enum with no errors → serialize immediately
  with [] <- errors,
       true <- extensions == %{},
       leaf_type when not is_nil(leaf_type) <- unwrap_to_scalar_or_enum(full_type),
       true <- value != nil or not non_null_type?(full_type) do
    serialized = serialize_leaf(leaf_type, value, bp_field)
    field_name = bp_field.alias || bp_field.name
    {{:serialized, field_name, serialized}, res}
  else
    _ -> build_result_full(value, bp_field, full_type, extensions, errors, res, source, path)
  end
end
```

Helper functions:
- `unwrap_to_scalar_or_enum/1` — unwraps NonNull, returns Scalar/Enum type or nil
- `non_null_type?/1` — checks if type is wrapped in NonNull
- `serialize_leaf/3` — returns `nil` for nil values; otherwise serializes with try/rescue preserving the field-aware `SerializationError`
- `build_result_full/8` — the current `build_result` logic, extracted

**`to_result/4` — Optimization B (raw scalar lists):**

Replace the `Type.List` clause:

```elixir
defp to_result(root_value, blueprint, %Type.List{of_type: inner_type}, extensions) do
  case unwrap_to_scalar_or_enum(inner_type) do
    nil ->
      # Complex inner type — wrap each item as before
      values = root_value |> List.wrap() |> Enum.map(&to_result(&1, blueprint, inner_type, extensions))
      %Result.List{values: values, emitter: blueprint, extensions: extensions}

    leaf_type ->
      values = List.wrap(root_value)
      if non_null_type?(inner_type) and Enum.any?(values, &is_nil/1) do
        # NonNull inner type with nil values — fall back for null propagation
        values = Enum.map(values, &to_result(&1, blueprint, inner_type, extensions))
        %Result.List{values: values, emitter: blueprint, extensions: extensions}
      else
        %Result.List{values: values, emitter: blueprint, extensions: extensions, raw_type: leaf_type}
      end
  end
end
```

**`walk_result/5` — handle compact forms:**

Add clauses (before the `%{values: values}` clause):
- `walk_result({:serialized, _, _} = result, ...)` → return as-is (needed when re-walking fields in async/batch second pass)
- `walk_result(%{values: _, raw_type: raw_type} = result, ...) when not is_nil(raw_type)` → return as-is

**`walk_result/5` — Optimization C (clear root_value):**

In the `%{fields: nil}` clause, set `root_value: nil` after resolving:

```elixir
def walk_result(%{fields: nil} = result, bp_node, _schema_type, res, path) do
  {fields, res} = resolve_fields(bp_node, res, result.root_value, path)
  {%{result | fields: fields, root_value: nil}, res}
end
```

**`propagate_null_trimming/1` — skip raw lists:**

Add clause before `%{values: values}`:
```elixir
defp propagate_null_trimming({%{raw_type: raw_type} = node, res}) when not is_nil(raw_type) do
  {node, res}
end
```

**`find_bad_child/1` and `non_null_list_violation?/1` — short-circuit raw lists:**

Add clauses before `%{values: values}`:
```elixir
defp find_bad_child(%{raw_type: raw_type}) when not is_nil(raw_type), do: false
defp non_null_list_violation?(%{raw_type: raw_type}) when not is_nil(raw_type), do: false
```

### 3. `lib/absinthe/phase/document/result.ex`

**`field_data/3` — handle compact tuples (Optimization A):**

Add clause before the existing `[field | fields]` clause:
```elixir
defp field_data([{:serialized, name, value} | fields], errors, acc) do
  field_data(fields, errors, [{name, value} | acc])
end
```

**`data/2` — handle raw lists (Optimization B):**

Add clause before `%{values: values}`:
```elixir
defp data(%{values: values, raw_type: raw_type} = node, errors) when not is_nil(raw_type) do
  raw_list_data(values, raw_type, node.emitter, errors)
end
```

**`raw_list_data/4` — serialize raw values in bulk:**

```elixir
defp raw_list_data(values, raw_type, emitter, errors) do
  serialized = Enum.map(values, fn
    nil -> nil
    v -> serialize_leaf_value(raw_type, v, emitter)
  end)
  {serialized, errors}
end
```

**Extract shared serialization helper:**

Move the current scalar/enum serialization logic from `data(%{value: value, emitter: emitter}, errors)` into a shared `serialize_leaf_value/3` function, reused by both `data/2` and `raw_list_data/4`. Preserve the try/rescue with the field-aware `Absinthe.SerializationError` message including schema location context.

**`list_data/3` — handle compact objects in lists:**

No change needed — compact tuples from Optimization A only appear in `field_data` (object fields), not in `list_data` (list items). List items remain full Result structs.

## What This Does NOT Change

- **Object lists** (`list_of(:some_object)`) — Result.Object structs still created per item (needed for field resolution)
- **Union/Interface resolution** — unchanged
- **Error handling** — non-null violations still detected and propagated correctly via the full Result.Leaf fallback
- **The streaming/defer/stream pipeline** — delegates to standard Resolution, benefits automatically
- **GraphQL API surface** — no changes to query shape, response format, or public-facing functions

## Internal Compatibility Note

The optimization changes the internal execution tree representation:

- `Result.List.values` may contain raw Elixir values (integers, strings, etc.) when `raw_type` is set
- Object `fields` lists may contain `{:serialized, name, value}` tuples alongside Result structs
- `Result.Object.root_value` will be `nil` after field resolution

Plugins or custom phases that inspect `blueprint.execution.result` should tolerate both representations. This is an internal change, not a GraphQL API change.

## Verification

Run the full test suite:
```bash
mix test
```

Key test files:
- `test/absinthe/execution/list_test.exs` — lists of scalars, nested lists, lists of objects
- `test/absinthe/phase/execution/non_null_test.exs` — null propagation in lists with NonNull
- `test/absinthe/integration/execution/serialization_test.exs` — scalar serialization
- `test/absinthe/integration/execution/simple_query_returning_list_test.exs` — integration test
- `test/absinthe/integration/execution/input_types/null/literal_to_element_of_type_list_of_T_test.exs` — nullable scalar list elements
- `test/absinthe/integration/execution/input_types/null/variable_to_type_list_of_T_element_test.exs` — nullable list elements from variables

Add targeted tests for:
- Lists of enums with nullable elements
- Lists of custom scalars with nullable elements
- Bad scalar values inside optimized raw lists raising the same field-aware `Absinthe.SerializationError`
- Eager serialization of scalar fields in objects within lists (the timeseries case)
- Mix of compact and non-compact fields in the same object
- Async/batch resolvers with compact sibling fields (second resolution pass re-walks compact tuples)

## Future Work (not in this PR)

- **Compact objects:** When ALL fields of a list-item object resolve to compact tuples, skip the `Result.Object` struct entirely and build the output map inline. This would eliminate the remaining 1,000,000+ Result.Object structs in the timeseries example.
- **Columnar list resolution:** Batch-resolve all items' fields together instead of per-item, reducing per-item Resolution struct overhead.

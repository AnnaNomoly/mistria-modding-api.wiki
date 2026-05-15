# API: MMAPI::Crafting::ForEachContext

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Iterates every value in `MMAPI::Crafting::Context`.

## Syntax

```cpp
template <typename Fn>
void ForEachContext(Fn fn);
```

## Parameters

`fn`
: A callable that accepts one `MMAPI::Crafting::Context` value.

## Usage

> Enum: [[MMAPI::Crafting::Context|API-MMAPI-Crafting-Context]]

```cpp
MMAPI::Crafting::ForEachContext([](MMAPI::Crafting::Context context) {
    // Build a config entry, lookup table, or UI option for each recipe context.
});
```

## Notes

The iteration order follows the enum values and the game's `__recipe_context__` array.

`MMAPI::Crafting::ContextCount` is the total number of `Context` values and can be used directly when manual iteration is preferred.

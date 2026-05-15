# API: MMAPI::Recipe::Hooks::AfterGenerateInfusions

> [[API Reference|API-Reference]] / [[MMAPI::Recipe|API-MMAPI-Recipe]]

Registers a callback that runs after the game's `generate_infusions@Recipe@Recipe` script. The wrapper resolves the recipe's `item_id` from the script's Self (null-guarded for the `item_id` member); the callback can inspect the generated infusions array and suppress it for restricted items.

## Syntax

```cpp
MMAPI::Status AfterGenerateInfusions(
    void(*callback)(MMAPI::Recipe::GenerateInfusionsContext&)
);
```

## Context

The callback receives [[MMAPI::Recipe::GenerateInfusionsContext|API-MMAPI-Recipe-GenerateInfusionsContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetItemId()` | Returns the recipe item ID whose infusions were generated, or `-1` if unavailable. |
| `ctx.GetInfusions()` | Returns the generated infusions array container. |
| `ctx.Count()` | Returns the current number of generated infusions. |
| `ctx.Clear()` | Clears the generated infusions array. |

## Parameters

`callback`
: A function called with a [[MMAPI::Recipe::GenerateInfusionsContext|API-MMAPI-Recipe-GenerateInfusionsContext]]. Use `ctx.GetItemId()` to identify the recipe (or `-1` if Self/item_id is unavailable), `ctx.GetInfusions()` to access the array container as a `YYTK::RValue`, `ctx.Count()` for the current entry count (live read of `__count`), and `ctx.Clear()` to empty the array.

## Usage

```cpp
static const std::unordered_set<int> restricted_item_ids = {
    /* sigil/key/orb item ids ... */
};

void HandleGenerateInfusions(MMAPI::Recipe::GenerateInfusionsContext& ctx)
{
    if (restricted_item_ids.contains(ctx.GetItemId()))
        ctx.Clear();
}

MMAPI::Recipe::Hooks::AfterGenerateInfusions(HandleGenerateInfusions);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

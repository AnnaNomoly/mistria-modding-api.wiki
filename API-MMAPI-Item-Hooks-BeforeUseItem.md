# API: MMAPI::Item::Hooks::BeforeUseItem

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs before the game processes an item use.

## Syntax

```cpp
MMAPI::Status BeforeUseItem(
    void(*callback)(MMAPI::Item::UseItemContext&)
);
```

## Context

The callback receives [[MMAPI::Item::UseItemContext|API-MMAPI-Item-UseItemContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetItemId()` | Returns the item ID from the item-use argument, or `-1` if unavailable. |
| `ctx.GetSelf()` | Returns the script `Self` captured at hook time. |
| `ctx.GetOther()` | Returns the script `Other` captured at hook time. |
| `ctx.Cancel()` | Prevents the current `use_item` call from running. |
| `ctx.IsAriUse()` | Returns true when Ari is using the item from inventory. |
| `ctx.IsWorldUse()` | Returns true when a world interactable is using the item. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Item::UseItemContext|API-MMAPI-Item-UseItemContext]]. Read `ctx.GetItemId()` to inspect the item; `ctx.GetSelf()` / `ctx.GetOther()` to distinguish the caller (e.g. inventory use vs world interactable triggering an item action); or call `ctx.Cancel()` to suppress the use.

## Usage

```cpp
void HandleUseItem(MMAPI::Item::UseItemContext& ctx)
{
    if (ctx.GetItemId() == cursed_item_id)
        ctx.Cancel();
}

MMAPI::Item::Hooks::BeforeUseItem(HandleUseItem);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

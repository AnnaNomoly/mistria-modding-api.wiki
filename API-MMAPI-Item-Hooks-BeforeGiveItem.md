# API: MMAPI::Item::Hooks::BeforeGiveItem

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs before the game's `give_item@Ari@Ari` script. The script awards an item struct (`Arguments[0]`) in a given quantity (`Arguments[1]`) to Ari. The callback can identify the item, override its infusion, and change the quantity, the item itself can't be swapped through this hook.

## Syntax

```cpp
MMAPI::Status BeforeGiveItem(
    void(*callback)(MMAPI::Item::GiveItemContext&)
);
```

## Context

The callback receives [[MMAPI::Item::GiveItemContext|API-MMAPI-Item-GiveItemContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetItemId()` | Returns the item ID being given, or `-1` if unavailable. |
| `ctx.IsItem(item_id)` | Returns true if the item being given matches that item ID. |
| `ctx.IsItem(internal_name)` | Returns true if the item being given matches that internal item name. |
| `ctx.SetInfusion(infusion)` | Sets the `infusion` member on the item struct when available. |
| `ctx.GetQuantity()` | Returns the quantity being given, or `0` if unavailable. |
| `ctx.SetQuantity(quantity)` | Replaces the quantity before the game processes it. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Item::GiveItemContext|API-MMAPI-Item-GiveItemContext]].

## Usage

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
static const std::unordered_map<int, int> bulk_quantity_overrides = {
    // populated from a custom item-quantity table at startup
};
static std::unordered_set<int> already_buffed;

void HandleGiveItem(MMAPI::Item::GiveItemContext& ctx)
{
    int item_id = ctx.GetItemId();
    if (item_id < 0 || already_buffed.contains(item_id))
        return;

    auto it = bulk_quantity_overrides.find(item_id);
    if (it == bulk_quantity_overrides.end())
        return;

    if (ctx.IsItem("sustaining_potion"))
        ctx.SetInfusion(MMAPI::Infusion::Ids::Restorative);

    ctx.SetQuantity(it->second);
    already_buffed.insert(item_id);
}

MMAPI::Item::Hooks::BeforeGiveItem(HandleGiveItem);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

# API: MMAPI::Item::Hooks::AfterGetUiIcon

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs after the game's `get_ui_icon` script for a live item. Lets a mod observe the computed sprite asset and substitute a custom one, required for mods that ship dynamic item sprites (e.g. tier-based weapon icons).

## Syntax

```cpp
MMAPI::Status AfterGetUiIcon(
    void(*callback)(MMAPI::Item::GetUiIconContext&)
);
```

## Context

The callback receives [[MMAPI::Item::GetUiIconContext|API-MMAPI-Item-GetUiIconContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSelf()` | Returns the live item instance whose icon is being resolved. |
| `ctx.GetItemId()` | Returns the item's `item_id`, or `-1` if unavailable. |
| `ctx.GetSpriteAsset()` | Returns the sprite asset the game computed. |
| `ctx.SetSpriteAsset(asset)` | Replaces the sprite asset the game receives. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Item::GetUiIconContext|API-MMAPI-Item-GetUiIconContext]]. Use `ctx.GetSelf()` to read the live item instance, `ctx.GetItemId()` to identify the item (or `-1` if Self is null or the live item struct lacks an `item_id` member), `ctx.GetSpriteAsset()` to see the sprite asset the game computed, and `ctx.SetSpriteAsset(...)` to override it.

## Usage

```cpp
void HandleGetUiIcon(MMAPI::Item::GetUiIconContext& ctx)
{
    if (ctx.GetItemId() != my_mod_custom_sword_item_id)
        return;

    int floor = MMAPI::Dungeon::GetFloorNumber();
    const char* sprite_name = (floor < 40) ? "spr_my_mod_sword_t0" : "spr_my_mod_sword_t1";

    ctx.SetSpriteAsset(MMAPI::Engine::AssetGetIndex(sprite_name));
}

MMAPI::Item::Hooks::AfterGetUiIcon(HandleGetUiIcon);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

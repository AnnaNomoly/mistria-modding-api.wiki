# API: MMAPI::Display::Hooks::BeforeVertigoDrawWithColor

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Registers a callback that runs before the game's `vertigo_draw_with_color` script, the screen-space sprite draw routine used for HUD elements and other UI overlays. Use this hook to dynamically substitute sprites being drawn in screen space.

> [!NOTE]
> This is the screen-space counterpart to [[Item::Hooks::AfterGetUiIcon|API-MMAPI-Item-Hooks-AfterGetUiIcon]]. HUD/menu sprites flow through `vertigo_draw_with_color`; world/game-space item sprites flow through `get_ui_icon`. Pick the hook that matches where the sprite is being drawn.

## Syntax

```cpp
MMAPI::Status BeforeVertigoDrawWithColor(
    void(*callback)(MMAPI::Display::VertigoDrawWithColorContext&)
);
```

## Context

The callback receives [[MMAPI::Display::VertigoDrawWithColorContext|API-MMAPI-Display-VertigoDrawWithColorContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSpriteName()` | Returns the sprite name resolved from the incoming asset, or an empty string view if unavailable. |
| `ctx.SetSpriteAsset(asset)` | Replaces the sprite asset before the game draws it. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Display::VertigoDrawWithColorContext|API-MMAPI-Display-VertigoDrawWithColorContext]]. Use `ctx.GetSpriteName()` to identify the sprite being drawn (empty if `Arguments[0]` isn't a sprite asset), and `ctx.SetSpriteAsset(...)` to override it with a custom sprite (typically `MMAPI::Engine::AssetGetIndex("spr_...")`).

## Usage

```cpp
void HandleVertigoDrawWithColor(MMAPI::Display::VertigoDrawWithColorContext& ctx)
{
    std::string_view sprite_name = ctx.GetSpriteName();
    if (sprite_name.empty())
        return;

    // Swap a HUD sprite for a mod-owned variant.
    if (sprite_name == "spr_ui_health_bar")
        ctx.SetSpriteAsset(MMAPI::Engine::AssetGetIndex("spr_my_mod_health_bar"));
}

MMAPI::Display::Hooks::BeforeVertigoDrawWithColor(HandleVertigoDrawWithColor);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

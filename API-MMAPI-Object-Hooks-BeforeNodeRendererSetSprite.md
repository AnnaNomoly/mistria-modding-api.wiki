# API: MMAPI::Object::Hooks::BeforeNodeRendererSetSprite

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Registers a callback that runs before an `obj_node_renderer` instance changes its sprite, fires every time a crop/forage/flower node (and similar node-rendered objects) wants to transition to a new sprite (e.g. growth stage advance, harvest, day rollover). Use `ctx.GetSelf()` for the renderer instance (read `MMAPI::Object::GetNode(self)` for the underlying node data, prototype, day_count, regrow_cycle, etc.), `ctx.GetSpriteAsset()` for the sprite the game is about to switch to, `ctx.SetSpriteAsset(...)` to substitute a different sprite (e.g. an overlay variant), and `ctx.Cancel()` to keep the previous sprite.

## Syntax

```cpp
MMAPI::Status BeforeNodeRendererSetSprite(
    void(*callback)(MMAPI::Object::NodeRendererSetSpriteContext&)
);
```

## Context

The callback receives [[MMAPI::Object::NodeRendererSetSpriteContext|API-MMAPI-Object-NodeRendererSetSpriteContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSelf()` | Returns the live `obj_node_renderer` instance whose sprite is being set. |
| `ctx.GetSpriteName()` | Returns the sprite name resolved from the incoming asset, or an empty string view if unavailable. |
| `ctx.GetSpriteAsset()` | Returns the sprite asset the renderer is about to use. |
| `ctx.SetSpriteAsset(asset)` | Replaces the sprite asset before the game draws it. |
| `ctx.Cancel()` | Prevents the renderer from switching sprites for this fire. |

## Usage

```cpp
MMAPI::Object::Hooks::BeforeNodeRendererSetSprite(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Object::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Object::NodeRendererSetSpriteContext|API-MMAPI-Object-NodeRendererSetSpriteContext]] reference.

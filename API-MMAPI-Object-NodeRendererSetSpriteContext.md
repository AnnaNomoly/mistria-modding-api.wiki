# API: MMAPI::Object::NodeRendererSetSpriteContext

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Context passed to [[MMAPI::Object::Hooks::BeforeNodeRendererSetSprite|API-MMAPI-Object-Hooks-BeforeNodeRendererSetSprite]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetSelf() const` | The live obj_node_renderer instance whose sprite is being set. Use `MMAPI::Object::GetNode(self)` to read the node data (prototype, day_count, etc.) backing this renderer. |
| `std::string_view GetSpriteName() const` | The sprite name the renderer is about to switch to, resolved via `sprite_get_name` on Arguments[0]. Empty if Arguments[0] isn't a sprite asset. |
| `YYTK::RValue GetSpriteAsset() const` | The sprite asset (VALUE_REF) the renderer is about to switch to. Empty RValue if unavailable. |
| `void SetSpriteAsset(YYTK::RValue sprite_asset)` | Substitutes the sprite asset the renderer will use this fire. Typically populated with `MMAPI::Engine::AssetGetIndex("spr_...")`. Writes through to the script's Arguments[0] so the trampoline sees the new asset. |
| `void Cancel()` | Prevents the game's set_sprite script from running this fire. The renderer keeps its previous sprite. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

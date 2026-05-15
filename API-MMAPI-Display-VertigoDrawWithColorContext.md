# API: MMAPI::Display::VertigoDrawWithColorContext

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Context passed to [[MMAPI::Display::Hooks::BeforeVertigoDrawWithColor|API-MMAPI-Display-Hooks-BeforeVertigoDrawWithColor]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `std::string_view GetSpriteName() const` | Returns the sprite name being drawn, extracted from `Arguments[0]` via `sprite_get_name`. Empty if `Arguments[0]` is not a sprite asset (e.g. it's a font, surface, or non-asset value). |
| `void SetSpriteAsset(YYTK::RValue sprite_asset)` | Overrides the sprite asset the game will draw in screen space. Typically populated with `MMAPI::Engine::AssetGetIndex("spr_...")`. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

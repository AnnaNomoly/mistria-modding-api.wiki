# API: MMAPI::Item::GetUiIconContext

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Context passed to [[MMAPI::Item::Hooks::AfterGetUiIcon|API-MMAPI-Item-Hooks-AfterGetUiIcon]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetSelf() const` | The live item instance the icon is being drawn for (the script's Self at hook time). |
| `int GetItemId() const` | The item_id read from the live item struct, or -1 if Self is null or the struct lacks an `item_id` member. |
| `YYTK::RValue GetSpriteAsset() const` | The sprite asset the game's get_ui_icon script produced. |
| `void SetSpriteAsset(YYTK::RValue sprite_asset)` | Overrides the sprite asset the game will use to draw this item's UI icon. Typically populated with `MMAPI::Engine::AssetGetIndex("spr_...")`. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

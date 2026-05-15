# API: MMAPI::Player::AfterUseActionContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::AfterUseActionComplete|API-MMAPI-Player-Hooks-AfterUseActionComplete]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetItemId() const` | Returns the item_id of the item Ari was using when the action completed. Sourced from the most recent non-undefined `held_item` callback, so it remains the consumed item even though the game has already removed it from inventory by the time this fires. -1 only if no held_item value has ever been observed this session (e.g. the action somehow fired before the game's first held_item resolution). |
| `YYTK::CInstance* GetSelf() const` | Ari's obj_ari CInstance, useful for invoking follow-up scripts that need the obj_ari calling context. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

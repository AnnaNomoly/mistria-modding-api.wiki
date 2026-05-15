# API: MMAPI::Player::HeldItemContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::AfterHeldItem|API-MMAPI-Player-Hooks-AfterHeldItem]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int GetItemId() const` | Returns the item_id of Ari's currently held item, or -1 if the game's held_item script returned an undefined Result (no item held) or the Result struct lacks an `item_id` member. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

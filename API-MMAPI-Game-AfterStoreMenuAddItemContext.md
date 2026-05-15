# API: MMAPI::Game::AfterStoreMenuAddItemContext

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Context passed to [[MMAPI::Game::Hooks::AfterStoreMenuAddItem|API-MMAPI-Game-Hooks-AfterStoreMenuAddItem]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `void RepeatOriginal(int additional_count)` | Schedules N additional invocations of the game's store-menu add-item script with the same arguments and calling context. The script has already run once before this callback fires, so passing 9 here makes the player's single click purchase 10 items total. Use for bulk-purchase mods (e.g. "click + hold Shift" buys a stack of an item). |
| `int GetRepeatCount() const` | Returns the additional-invocation count currently scheduled. Zero means the original ran once with no extras. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

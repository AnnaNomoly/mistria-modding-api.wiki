# API: MMAPI::Game::Hooks::AfterStoreMenuAddItem

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Registers a callback that runs after the player adds an item to their store cart. The script hooked is the anonymous "buy" handler, it fires once per click on a store entry, after the game has applied the standard 1-item purchase. Call `ctx.RepeatOriginal(N)` to fire N more invocations with the same arguments, multiplying the purchase quantity by `N + 1` (useful for bulk-purchase mods that key off a held modifier). Replays run through the trampoline, so the user callback never re-fires from within its own scope.

## Syntax

```cpp
MMAPI::Status AfterStoreMenuAddItem(
    void(*callback)(MMAPI::Game::AfterStoreMenuAddItemContext&)
);
```

## Context

The callback receives [[MMAPI::Game::AfterStoreMenuAddItemContext|API-MMAPI-Game-AfterStoreMenuAddItemContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.RepeatOriginal(count)` | Schedules additional invocations of the original store-menu add-item script with the same arguments. |
| `ctx.GetRepeatCount()` | Returns the number of additional invocations currently scheduled. |

## Usage

```cpp
MMAPI::Game::Hooks::AfterStoreMenuAddItem(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Game::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Game::AfterStoreMenuAddItemContext|API-MMAPI-Game-AfterStoreMenuAddItemContext]] reference.

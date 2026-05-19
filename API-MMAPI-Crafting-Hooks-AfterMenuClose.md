# API: MMAPI::Crafting::Hooks::AfterMenuClose

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Registers a callback that runs after the game's `on_close@CraftingMenu@CraftingMenu` script. The dispatcher clears the latched context immediately before invoking the callback, so `TryGetCurrentContext()` already returns nullopt by the time this fires.

## Syntax

```cpp
MMAPI::Status AfterMenuClose(void(*callback)());
```

## Usage

```cpp
MMAPI::Crafting::Hooks::AfterMenuClose(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Crafting::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.

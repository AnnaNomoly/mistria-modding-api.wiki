# API: MMAPI::Crafting::Hooks::AfterMenuOpen

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Registers a callback that runs after the game's `initialize@CraftingMenu@CraftingMenu` script, i.e. after the crafting menu opens. The context-tracking dispatcher has already latched the menu's discipline by the time this fires, so callbacks can call `MMAPI::Crafting::TryGetCurrentContext()` from here to branch on discipline.

## Syntax

```cpp
MMAPI::Status AfterMenuOpen(void(*callback)());
```

## Usage

```cpp
MMAPI::Crafting::Hooks::AfterMenuOpen(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Crafting::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.

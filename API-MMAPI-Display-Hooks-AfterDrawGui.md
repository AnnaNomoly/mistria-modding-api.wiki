# API: MMAPI::Display::Hooks::AfterDrawGui

> [[API Reference|API-Reference]] / [[MMAPI::Display|API-MMAPI-Display]]

Registers a callback that runs after the game's `on_draw_gui@Display@Display` script, the per-frame GUI draw pass. Use for input polling, overlay drawing, or any other per-frame mod logic gated on the game being actively drawing.

## Syntax

```cpp
MMAPI::Status AfterDrawGui(void(*callback)());
```

## Usage

```cpp
MMAPI::Display::Hooks::AfterDrawGui(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Display::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.

# API: MMAPI::Weather::Hooks::AfterRoomStart

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Registers a callback that runs after the game's `on_room_start@WeatherManager@Weather` script. Fires on every room load (any room, not just dungeon rooms), use this for cross-cutting room-entry work that must happen after the WeatherManager has handled the transition. Read `ctx.GetSelf()` / `ctx.GetOther()` to invoke follow-up scripts that need the WeatherManager calling context.

## Syntax

```cpp
MMAPI::Status AfterRoomStart(
    void(*callback)(MMAPI::Weather::AfterRoomStartContext&)
);
```

## Context

The callback receives [[MMAPI::Weather::AfterRoomStartContext|API-MMAPI-Weather-AfterRoomStartContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSelf()` | Returns the WeatherManager instance from this room-start call. |
| `ctx.GetOther()` | Returns the script `Other` value from this room-start call. |

## Usage

```cpp
MMAPI::Weather::Hooks::AfterRoomStart(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Weather::Enable()`.

## Notes

This hook uses a context struct. The callback receives a mutable [[MMAPI::Weather::AfterRoomStartContext|API-MMAPI-Weather-AfterRoomStartContext]] reference.

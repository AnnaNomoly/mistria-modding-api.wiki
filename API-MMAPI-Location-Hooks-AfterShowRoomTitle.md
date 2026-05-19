# API: MMAPI::Location::Hooks::AfterShowRoomTitle

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Registers a callback that runs after the game's `show_room_title` script, the moment the on-screen location banner appears (only fires for rooms with a named banner, not every room transition). This is a later signal than AfterGoToRoom: by the time the banner shows, the room is fully set up and Ari is in position, which is the right timing for "spawn something in the new area" patterns. Pair with `Location::TryGetCurrentLocation()` inside the callback to filter by destination.

## Syntax

```cpp
MMAPI::Status AfterShowRoomTitle(void(*callback)());
```

## Usage

```cpp
MMAPI::Location::Hooks::AfterShowRoomTitle(callback);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Location::Enable()`.

## Notes

This hook does not use a context struct. The callback is parameterless: `void OnCallback()`.

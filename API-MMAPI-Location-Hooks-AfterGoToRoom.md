# API: MMAPI::Location::Hooks::AfterGoToRoom

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Registers a callback that runs after the game's `goto_gm_room` script.

## Syntax

```cpp
MMAPI::Status AfterGoToRoom(
    void(*callback)(MMAPI::Location::AfterGoToRoomContext&)
);
```

## Context

The callback receives [[MMAPI::Location::AfterGoToRoomContext|API-MMAPI-Location-AfterGoToRoomContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetRoomName()` | Returns the GM room name the game just transitioned to, or an empty string view if unavailable. |

## Parameters

`callback`
: A function called with a [[MMAPI::Location::AfterGoToRoomContext|API-MMAPI-Location-AfterGoToRoomContext]] describing the room being entered. Read `ctx.GetRoomName()` to inspect the destination.

## Usage

```cpp
void HandleGoToRoom(MMAPI::Location::AfterGoToRoomContext& ctx)
{
    if (ctx.GetRoomName().starts_with("rm_mines"))
    {
        // Entered a mines room.
    }
}

MMAPI::Location::Hooks::AfterGoToRoom(HandleGoToRoom);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

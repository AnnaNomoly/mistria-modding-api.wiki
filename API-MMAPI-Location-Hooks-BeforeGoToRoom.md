# API: MMAPI::Location::Hooks::BeforeGoToRoom

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Registers a callback that runs before the game's `goto_gm_room` script. Use this to inspect the originally-intended destination and optionally redirect the transition to a different GM room.

## Syntax

```cpp
MMAPI::Status BeforeGoToRoom(
    void(*callback)(MMAPI::Location::BeforeGoToRoomContext&)
);
```

## Context

The callback receives [[MMAPI::Location::BeforeGoToRoomContext|API-MMAPI-Location-BeforeGoToRoomContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.TryGetOriginalDestination(destination)` | Reads the destination the game originally requested, snapshotted at hook entry. Returns false for non-room values, first-sight procedural dungeon rooms, or uncached rooms. |
| `ctx.SetTargetRoom(gm_room_name)` | Replaces the target with a valid GM room asset and returns true if the replacement was applied. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Location::BeforeGoToRoomContext|API-MMAPI-Location-BeforeGoToRoomContext]].

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
void HandleBeforeGoToRoom(MMAPI::Location::BeforeGoToRoomContext& ctx)
{
    MMAPI::Location::Ids destination;
    if (!ctx.TryGetOriginalDestination(destination))
        return;

    // Redirect the dungeon entry into a boss ritual chamber based on mod state.
    if (destination == MMAPI::Location::Ids::Dungeon && boss_battle_pending)
        ctx.SetTargetRoom("rm_mines_tide_ritual_chamber");
}

MMAPI::Location::Hooks::BeforeGoToRoom(HandleBeforeGoToRoom);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

> [!NOTE]
> There is no `Cancel()`, short-circuiting `go_to_room` is unsupported and leaves the engine in an undefined state. To redirect a transition, use `SetTargetRoom` to swap in an alternative destination instead.

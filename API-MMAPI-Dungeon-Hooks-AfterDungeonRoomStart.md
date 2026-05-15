# API: MMAPI::Dungeon::Hooks::AfterDungeonRoomStart

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Registers a callback that runs after the game's `on_room_start` script for a dungeon runner room. Each dungeon floor is a distinct GameMaker room, so this hook also fires once per floor. `ctx.GetFloorNumber()` returns the freshly-updated floor count. The callback receives a [[MMAPI::Dungeon::DungeonRoomStartContext|API-MMAPI-Dungeon-DungeonRoomStartContext]] exposing the live DungeonRunner instance and the Self/Other pair needed to invoke other DungeonRunner-bound scripts (`SpawnLadder`, `SpawnMonster`, etc.) without having to fetch them from elsewhere.

## Syntax

```cpp
MMAPI::Status AfterDungeonRoomStart(
    void(*callback)(MMAPI::Dungeon::DungeonRoomStartContext&)
);
```

## Context

The callback receives [[MMAPI::Dungeon::DungeonRoomStartContext|API-MMAPI-Dungeon-DungeonRoomStartContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetDungeonRunner()` | Returns the live DungeonRunner instance for this room start. |
| `ctx.GetSelf()` | Alias for `ctx.GetDungeonRunner()`. |
| `ctx.GetOther()` | Returns the script `Other` value from this room-start call. |
| `ctx.GetFloorNumber()` | Returns the current dungeon floor number, 1-indexed. |

## Parameters

`callback`
: A function called with a [[MMAPI::Dungeon::DungeonRoomStartContext|API-MMAPI-Dungeon-DungeonRoomStartContext]] after a dungeon room finishes initializing. Use `ctx.GetDungeonRunner()` (alias `ctx.GetSelf()`) and `ctx.GetOther()` to access the live DungeonRunner pair.

## Usage

```cpp
void HandleDungeonRoomStart(MMAPI::Dungeon::DungeonRoomStartContext& ctx)
{
    // React to entering a new dungeon room. ctx.GetDungeonRunner() exposes the
    // live DungeonRunner Self if you need it for custom GML script calls.
    MMAPI::Dungeon::SpawnLadder(100, 100);
}

MMAPI::Dungeon::Hooks::AfterDungeonRoomStart(HandleDungeonRoomStart);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

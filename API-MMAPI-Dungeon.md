# API: MMAPI::Dungeon

Contains helpers and hooks for dungeon rooms, ladders, and floor state.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Dungeon::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Dungeon::Enable`](API-MMAPI-Dungeon-Enable.md)

### Types And Contexts

- [`MMAPI::Dungeon::DungeonRoomStartContext`](API-MMAPI-Dungeon-DungeonRoomStartContext.md)
- [`MMAPI::Dungeon::SpawnLadderContext`](API-MMAPI-Dungeon-SpawnLadderContext.md)

### Hooks

- [`MMAPI::Dungeon::Hooks::AfterDungeonRoomStart`](API-MMAPI-Dungeon-Hooks-AfterDungeonRoomStart.md)
- [`MMAPI::Dungeon::Hooks::BeforeSpawnLadder`](API-MMAPI-Dungeon-Hooks-BeforeSpawnLadder.md)

### Functions

- [`MMAPI::Dungeon::EnterDungeon`](API-MMAPI-Dungeon-EnterDungeon.md)
- [`MMAPI::Dungeon::GetFloorNumber`](API-MMAPI-Dungeon-GetFloorNumber.md)
- [`MMAPI::Dungeon::IsCurrentRoomDungeonFloor`](API-MMAPI-Dungeon-IsCurrentRoomDungeonFloor.md)
- [`MMAPI::Dungeon::IsDungeonRoom`](API-MMAPI-Dungeon-IsDungeonRoom.md)
- [`MMAPI::Dungeon::SpawnLadder`](API-MMAPI-Dungeon-SpawnLadder.md)

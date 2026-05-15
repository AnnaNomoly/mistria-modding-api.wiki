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

- [[MMAPI::Dungeon::Enable|API-MMAPI-Dungeon-Enable]]

### Types And Contexts

- [[MMAPI::Dungeon::DungeonRoomStartContext|API-MMAPI-Dungeon-DungeonRoomStartContext]]
- [[MMAPI::Dungeon::SpawnLadderContext|API-MMAPI-Dungeon-SpawnLadderContext]]

### Hooks

- [[MMAPI::Dungeon::Hooks::AfterDungeonRoomStart|API-MMAPI-Dungeon-Hooks-AfterDungeonRoomStart]]
- [[MMAPI::Dungeon::Hooks::BeforeSpawnLadder|API-MMAPI-Dungeon-Hooks-BeforeSpawnLadder]]

### Functions

- [[MMAPI::Dungeon::EnterDungeon|API-MMAPI-Dungeon-EnterDungeon]]
- [[MMAPI::Dungeon::GetFloorNumber|API-MMAPI-Dungeon-GetFloorNumber]]
- [[MMAPI::Dungeon::IsCurrentRoomDungeonFloor|API-MMAPI-Dungeon-IsCurrentRoomDungeonFloor]]
- [[MMAPI::Dungeon::IsDungeonRoom|API-MMAPI-Dungeon-IsDungeonRoom]]
- [[MMAPI::Dungeon::SpawnLadder|API-MMAPI-Dungeon-SpawnLadder]]

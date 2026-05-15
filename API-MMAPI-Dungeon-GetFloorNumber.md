# API: MMAPI::Dungeon::GetFloorNumber

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Returns the player's current dungeon floor number, 1-indexed (1 = first floor). Returns 0 when the player is not in a dungeon-related room (overworld, indoor buildings, etc.).

Includes seal rooms, `rm_water_seal` returns 20, `rm_earth_seal` returns 40, `rm_fire_seal` returns 60, `rm_ruins_seal`/`rm_void_seal` return 80. For the stricter "in an active mines floor" check, use [[IsCurrentRoomDungeonFloor|API-MMAPI-Dungeon-IsCurrentRoomDungeonFloor]].

The floor counter is updated by an internal `goto_gm_room` subscriber so the value is set before any subsequent dungeon hooks (including `on_room_start@DungeonRunner`) run. Reset to 0 on return-to-title.

## Syntax

```cpp
int GetFloorNumber();
```

## Usage

```cpp
int floor = MMAPI::Dungeon::GetFloorNumber();
if (floor >= 60)
{
    // Player is in the lava biome or deeper.
}
```

## Return Value

The current dungeon floor (1-indexed), or `0` if the player is not in a dungeon-related room.

> [!IMPORTANT]
> [[MMAPI::Dungeon::EnterDungeon|API-MMAPI-Dungeon-EnterDungeon]] takes a **0-indexed** floor argument. If passing `GetFloorNumber()` to `EnterDungeon`, subtract 1.

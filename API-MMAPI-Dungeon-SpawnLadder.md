# API: MMAPI::Dungeon::SpawnLadder

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Spawns a dungeon ladder at the given room coordinates. MMAPI uses the latched DungeonRunner context, so callers do not need to pass Self/Other.

The spawn_ladder script is bound to the DungeonRunner singleton. Ladders only make sense in a dungeon room.

## Syntax

```cpp
bool SpawnLadder(int64_t x_coord, int64_t y_coord);
```

## Parameters

`x_coord`
: The X position in room pixel coordinates. The value is converted to the internal ladder grid before being passed to the game.

`y_coord`
: The Y position in room pixel coordinates. The value is converted to the internal ladder grid before being passed to the game.

## Usage

```cpp
MMAPI::Dungeon::SpawnLadder(ari_x, ari_y);
```

> [!IMPORTANT]
> Requires [[MMAPI::Dungeon::Enable|API-MMAPI-Dungeon-Enable]] to have been called and at least one dungeon room to have been entered this session (the DungeonRunner is latched from the on_room_start hook).

## Return Value

`true` if the ladder script was invoked; `false` if no DungeonRunner has been latched yet (mod just initialized, player still outside any dungeon, etc.).

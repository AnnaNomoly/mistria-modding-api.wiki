# API: MMAPI::Monster::SpawnMonster

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Spawns a monster at the given room coordinates on a dungeon floor. MMAPI uses the latched DungeonRunner context, so callers do not need to pass Self/Other.

## Syntax

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
bool SpawnMonster(int room_x, int room_y, MMAPI::Monster::Ids monster);
```

## Parameters

`room_x`
: The X position in room coordinates where the monster should spawn.

`room_y`
: The Y position in room coordinates where the monster should spawn.

`monster`
: The monster type to spawn. Use one of the values from [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]].

## Usage

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
MMAPI::Monster::SpawnMonster(200, 160, MMAPI::Monster::Ids::RockclodBlue);
```

> [!IMPORTANT]
> Requires [[MMAPI::Monster::Enable|API-MMAPI-Monster-Enable]] to have been called and at least one dungeon room to have been entered this session (the DungeonRunner is latched from the on_room_start hook).

## Return Value

`true` if the spawn script was invoked; `false` if no DungeonRunner has been latched yet.

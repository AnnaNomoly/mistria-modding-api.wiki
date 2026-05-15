# API: MMAPI::Dungeon::IsDungeonRoom

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Checks whether the current room is a dungeon room according to the game's own dungeon-room check.

## Syntax

```cpp
bool IsDungeonRoom();
```

## Parameters

This function has no parameters.

## Usage

```cpp
MMAPI::Dungeon::Enable();

if (MMAPI::Dungeon::IsDungeonRoom())
{
    // Ari is in a dungeon room.
}
```

## Return Value

Returns `true` if the current room is a dungeon room; otherwise `false`.

## Notes

Requires [[MMAPI::Dungeon::Enable|API-MMAPI-Dungeon-Enable]] to have been called.

MMAPI caches the result from the game's `is_dungeon_room` script when the game calls it. It returns `false` before that script has been observed in the current session, and the cache is cleared when the game returns to the title screen.

This uses the game's broader dungeon-room definition, which includes seal and boss rooms. Use [[IsCurrentRoomDungeonFloor|API-MMAPI-Dungeon-IsCurrentRoomDungeonFloor]] for the stricter active-floor check.

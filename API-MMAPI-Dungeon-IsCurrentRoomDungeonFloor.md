# API: MMAPI::Dungeon::IsCurrentRoomDungeonFloor

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Returns `true` when the current GameMaker room is an active dungeon floor, a mines room where dungeon-run gameplay happens. Excludes the mines entry (`rm_mines_entry`) and seal or boss rooms.

This is stricter than [[IsDungeonRoom|API-MMAPI-Dungeon-IsDungeonRoom]], which follows the game's broader dungeon-room check.

## Syntax

```cpp
bool IsCurrentRoomDungeonFloor();
```

## Usage

```cpp
if (MMAPI::Dungeon::IsCurrentRoomDungeonFloor())
{
    int floor = MMAPI::Dungeon::GetFloorNumber();
    // ...
}
```

## Return Value

`true` if the current room is an active dungeon floor; otherwise `false`.

## Notes

This function checks the current room name directly and does not require `MMAPI::Dungeon::Enable()`.

# API: MMAPI::Game::GetCurrentRoomName

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Returns the current GM room name.

## Syntax

```cpp
std::string GetCurrentRoomName();
```

## Usage

```cpp
std::string current_room = MMAPI::Game::GetCurrentRoomName();
if (current_room == "rm_mines_entry")
{
    // Current room logic.
}
```

## Return Value

Returns the current GM room name, or an empty string if it cannot be read.

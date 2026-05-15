# API: MMAPI::Game::CurrentRoomNameContains

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Returns true if the current GM room name contains the provided text.

## Syntax

```cpp
bool CurrentRoomNameContains(const std::string& room_name_part);
```

## Parameters

#### room_name_part

The text to search for in the current GM room name.

## Usage

```cpp
if (MMAPI::Game::CurrentRoomNameContains("rm_mines"))
{
    // Mines logic.
}
```

## Return Value

Returns `true` when the current GM room name contains `room_name_part`; otherwise returns `false`.

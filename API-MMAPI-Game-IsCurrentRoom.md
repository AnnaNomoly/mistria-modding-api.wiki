# API: MMAPI::Game::IsCurrentRoom

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Returns true if the current GM room name exactly matches the provided room name.

## Syntax

```cpp
bool IsCurrentRoom(const std::string& room_name);
```

## Parameters

#### room_name

The GM room name to compare against.

## Usage

```cpp
if (MMAPI::Game::IsCurrentRoom("rm_farm"))
{
    // Farm logic.
}
```

## Return Value

Returns `true` when the current GM room name exactly matches `room_name`; otherwise returns `false`.

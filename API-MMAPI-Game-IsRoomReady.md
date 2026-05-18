# API: MMAPI::Game::IsRoomReady

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Returns whether the current room value is safe to use with room-dependent game helpers.

## Syntax

```cpp
bool IsRoomReady();
```

## Usage

Use this before calling room-dependent logic from early object callbacks or other startup-sensitive code.

```cpp
if (!MMAPI::Game::IsRoomReady())
    return;

if (MMAPI::Dungeon::IsDungeonRoom())
{
    // Dungeon room logic.
}
```

## Return Value

Returns `true` when the `room` builtin contains a valid room reference; otherwise returns `false`.

## Notes

Some game scripts expect `room` to be valid. During startup, save loading, or room transitions, `room` may not be ready yet. Use this as a guard when calling helpers that depend on current-room game state.

When `room` is not ready, room-context GML scripts can fail inside engine helpers such as `asset_has_tags(room, ...)`.

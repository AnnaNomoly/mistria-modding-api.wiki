# API: MMAPI::Quest::State

> [[API Reference|API-Reference]] / [[MMAPI::Quest|API-MMAPI-Quest]]

Represents the game's stored quest state values.

## Syntax

```cpp
enum class State : int
{
    Inactive  = 0,
    Active    = 1,
    Completed = 2
};
```

## Values

| Value | Meaning |
| ----- | ------- |
| `Inactive` | The quest is not active or completed. |
| `Active` | The quest is currently active. |
| `Completed` | The quest has been completed. |

## Notes

These values correspond to `globalInstance.__quest_state__`.

# API: MMAPI::NPC::HeartPointsChangedContext

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Context passed to [[MMAPI::NPC::Hooks::BeforeHeartPointsChange|API-MMAPI-NPC-Hooks-BeforeHeartPointsChange]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetAmount() const` | Returns the NPC heart-point delta the game is about to apply. Positive values increase affection and negative values reduce it. |
| `void SetAmount(double amount)` | Replaces the delta before the game applies it. Set this to `0.0` to suppress the change. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

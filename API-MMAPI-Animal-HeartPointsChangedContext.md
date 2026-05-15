# API: MMAPI::Animal::HeartPointsChangedContext

Context passed to [`MMAPI::Animal::Hooks::BeforeHeartPointsChange`](API-MMAPI-Animal-Hooks-BeforeHeartPointsChange.md).

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetAmount() const` | Returns the animal heart-point delta the game is about to apply. Positive values increase affection and negative values reduce it. |
| `void SetAmount(double amount)` | Replaces the delta before the game applies it. Set this to `0.0` to suppress the change. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

# API: MMAPI::Player::NodeInteractionContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::BeforeChopNode|API-MMAPI-Player-Hooks-BeforeChopNode]], [[MMAPI::Player::Hooks::BeforePickNode|API-MMAPI-Player-Hooks-BeforePickNode]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetDamageModifier() const` | Returns the damage modifier the game is about to apply to the node interaction (Arguments[4] on pick_node / chop_node). Negative values are the "charged tool damage penalty" the game applies when the action covers a wider area at reduced per-hit damage. |
| `void SetDamageModifier(double value)` | Overrides the damage modifier, writes through to the script's Arguments[4]. Use to clamp the penalty (e.g. `SetDamageModifier(0.0)` to neutralize negative penalties). |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

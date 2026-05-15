# API: MMAPI::Spell::CanCastSpellContext

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Context passed to [[MMAPI::Spell::Hooks::AfterCanCastSpell|API-MMAPI-Spell-Hooks-AfterCanCastSpell]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Spell::Ids GetSpell() const` | Returns the spell being checked. |
| `bool GetResult() const` | Returns the can-cast result as computed by the game. |
| `void SetResult(bool can_cast)` | Overrides whether the game allows casting this spell. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

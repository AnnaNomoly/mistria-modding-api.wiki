# API: MMAPI::Spell::BeforeSpellCastContext

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Context passed to [[MMAPI::Spell::Hooks::BeforeSpellCast|API-MMAPI-Spell-Hooks-BeforeSpellCast]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Spell::Ids GetSpell() const` | Returns the spell being cast. |
| `void SetSpell(MMAPI::Spell::Ids spell)` | Substitutes the spell the game will cast. The trampoline runs with the new id rather than the original. Useful for "redirect this spell to a different one" patterns (e.g. routing a custom variant cast to fire_breath so it triggers fire breath's status effect chain). |
| `void Cancel()` | Prevents the game's cast_spell script from running. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

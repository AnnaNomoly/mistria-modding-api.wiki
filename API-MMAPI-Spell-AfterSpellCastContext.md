# API: MMAPI::Spell::AfterSpellCastContext

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Context passed to [[MMAPI::Spell::Hooks::AfterSpellCast|API-MMAPI-Spell-Hooks-AfterSpellCast]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Spell::Ids GetSpell() const` | Returns the spell that was cast. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

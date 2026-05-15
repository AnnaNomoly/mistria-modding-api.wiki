# API: MMAPI::Spell::AfterSpellCastContext

Context passed to [`MMAPI::Spell::Hooks::AfterSpellCast`](API-MMAPI-Spell-Hooks-AfterSpellCast.md).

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

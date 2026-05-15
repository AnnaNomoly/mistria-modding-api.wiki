# API: MMAPI::Spell

Contains spell identifiers, spell cost helpers, spell casting helpers, and spell hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Spell::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Spell::Enable`](API-MMAPI-Spell-Enable.md)

### Types And Contexts

- [`MMAPI::Spell::AfterSpellCastContext`](API-MMAPI-Spell-AfterSpellCastContext.md)
- [`MMAPI::Spell::BeforeSpellCastContext`](API-MMAPI-Spell-BeforeSpellCastContext.md)
- [`MMAPI::Spell::CanCastSpellContext`](API-MMAPI-Spell-CanCastSpellContext.md)
- [`MMAPI::Spell::Ids`](API-MMAPI-Spell-Ids.md)

### Hooks

- [`MMAPI::Spell::Hooks::AfterCanCastSpell`](API-MMAPI-Spell-Hooks-AfterCanCastSpell.md)
- [`MMAPI::Spell::Hooks::AfterSpellCast`](API-MMAPI-Spell-Hooks-AfterSpellCast.md)
- [`MMAPI::Spell::Hooks::BeforeSpellCast`](API-MMAPI-Spell-Hooks-BeforeSpellCast.md)

### Functions

- [`MMAPI::Spell::CanCast`](API-MMAPI-Spell-CanCast.md)
- [`MMAPI::Spell::Cast`](API-MMAPI-Spell-Cast.md)
- [`MMAPI::Spell::ForEachId`](API-MMAPI-Spell-ForEachId.md)
- [`MMAPI::Spell::GetCost`](API-MMAPI-Spell-GetCost.md)
- [`MMAPI::Spell::SetCost`](API-MMAPI-Spell-SetCost.md)


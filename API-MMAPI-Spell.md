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

- [[MMAPI::Spell::Enable|API-MMAPI-Spell-Enable]]

### Types And Contexts

- [[MMAPI::Spell::AfterSpellCastContext|API-MMAPI-Spell-AfterSpellCastContext]]
- [[MMAPI::Spell::BeforeSpellCastContext|API-MMAPI-Spell-BeforeSpellCastContext]]
- [[MMAPI::Spell::CanCastSpellContext|API-MMAPI-Spell-CanCastSpellContext]]
- [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

### Hooks

- [[MMAPI::Spell::Hooks::AfterCanCastSpell|API-MMAPI-Spell-Hooks-AfterCanCastSpell]]
- [[MMAPI::Spell::Hooks::AfterSpellCast|API-MMAPI-Spell-Hooks-AfterSpellCast]]
- [[MMAPI::Spell::Hooks::BeforeSpellCast|API-MMAPI-Spell-Hooks-BeforeSpellCast]]

### Functions

- [[MMAPI::Spell::CanCast|API-MMAPI-Spell-CanCast]]
- [[MMAPI::Spell::Cast|API-MMAPI-Spell-Cast]]
- [[MMAPI::Spell::ForEachId|API-MMAPI-Spell-ForEachId]]
- [[MMAPI::Spell::GetCost|API-MMAPI-Spell-GetCost]]
- [[MMAPI::Spell::SetCost|API-MMAPI-Spell-SetCost]]


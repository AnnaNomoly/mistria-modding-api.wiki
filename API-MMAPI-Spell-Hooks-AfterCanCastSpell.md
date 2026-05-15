# API: MMAPI::Spell::Hooks::AfterCanCastSpell

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Registers a callback that runs after the game's `can_cast_spell` check and lets your mod override the result.

## Syntax

```cpp
MMAPI::Status AfterCanCastSpell(
    void(*callback)(MMAPI::Spell::CanCastSpellContext&)
);
```

## Context

The callback receives [[MMAPI::Spell::CanCastSpellContext|API-MMAPI-Spell-CanCastSpellContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSpell()` | Returns the spell being checked. |
| `ctx.GetResult()` | Returns the can-cast verdict the game computed. |
| `ctx.SetResult(value)` | Replaces whether the game allows this spell cast. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Spell::CanCastSpellContext|API-MMAPI-Spell-CanCastSpellContext]] containing the spell ID and the game's computed result.

## Usage

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
void HandleCanCastSpell(MMAPI::Spell::CanCastSpellContext& ctx)
{
    // Force a specific spell to always be castable.
    if (ctx.GetSpell() == MMAPI::Spell::Ids::SummonRain)
        ctx.SetResult(true);
}

MMAPI::Spell::Hooks::AfterCanCastSpell(HandleCanCastSpell);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

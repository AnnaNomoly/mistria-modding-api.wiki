# API: MMAPI::Spell::Hooks::AfterSpellCast

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Registers a callback that runs after the game's `cast_spell` script. Use this to fire set-bonus, accumulator, or counter logic that should only run once the game has actually processed the cast.

## Syntax

```cpp
MMAPI::Status AfterSpellCast(
    void(*callback)(MMAPI::Spell::AfterSpellCastContext&)
);
```

## Context

The callback receives [[MMAPI::Spell::AfterSpellCastContext|API-MMAPI-Spell-AfterSpellCastContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSpell()` | Returns the spell that was cast. |

## Parameters

`callback`
: A function called with a [[MMAPI::Spell::AfterSpellCastContext|API-MMAPI-Spell-AfterSpellCastContext]]. Use `ctx.GetSpell()` to identify the spell that was cast (`MMAPI::Spell::Ids` enum).

## Usage

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
static int spells_cast_this_floor = 0;

void HandleAfterSpellCast(MMAPI::Spell::AfterSpellCastContext& ctx)
{
    // Accumulate per-cast set-bonus value when the cast actually went through
    // (the BeforeSpellCast cancel/skip paths won't reach here).
    if (ctx.GetSpell() != MMAPI::Spell::Ids::SummonRain)
        ++spells_cast_this_floor;
}

MMAPI::Spell::Hooks::AfterSpellCast(HandleAfterSpellCast);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

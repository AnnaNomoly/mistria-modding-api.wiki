# API: MMAPI::Spell::Hooks::BeforeSpellCast

> [[API Reference|API-Reference]] / [[MMAPI::Spell|API-MMAPI-Spell]]

Registers a callback that runs before the game processes a spell cast.

## Syntax

```cpp
MMAPI::Status BeforeSpellCast(
    void(*callback)(MMAPI::Spell::BeforeSpellCastContext&)
);
```

## Context

The callback receives [[MMAPI::Spell::BeforeSpellCastContext|API-MMAPI-Spell-BeforeSpellCastContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSpell()` | Returns the spell the game is about to cast. |
| `ctx.SetSpell(spell)` | Replaces the spell ID before the game casts it. |
| `ctx.Cancel()` | Prevents the current `cast_spell` call from running. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Spell::BeforeSpellCastContext|API-MMAPI-Spell-BeforeSpellCastContext]] describing the spell about to be cast.

## Usage

```cpp
void HandleSpellCast(MMAPI::Spell::BeforeSpellCastContext& ctx)
{
    // Inspect or react to the spell being cast.
}

MMAPI::Spell::Hooks::BeforeSpellCast(HandleSpellCast);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

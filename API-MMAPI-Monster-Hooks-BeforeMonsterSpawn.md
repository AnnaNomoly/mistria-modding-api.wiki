# API: MMAPI::Monster::Hooks::BeforeMonsterSpawn

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Registers a callback that runs before the game spawns a monster.

## Syntax

```cpp
MMAPI::Status BeforeMonsterSpawn(
    void(*callback)(MMAPI::Monster::SpawnMonsterContext&)
);
```

## Context

The callback receives [[MMAPI::Monster::SpawnMonsterContext|API-MMAPI-Monster-SpawnMonsterContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetMonster()` | Returns the monster type the game is about to spawn. |
| `ctx.SetMonster(monster)` | Replaces the monster type before the game spawns it. |
| `ctx.Cancel()` | Prevents the current monster spawn call from running. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Monster::SpawnMonsterContext|API-MMAPI-Monster-SpawnMonsterContext]]. Use `ctx.SetMonster()` to change which monster spawns, or `ctx.Cancel()` to prevent the spawn entirely.

## Usage

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
void HandleMonsterSpawn(MMAPI::Monster::SpawnMonsterContext& ctx)
{
    // Replace mimics with regular bats for accessibility.
    if (ctx.GetMonster() == MMAPI::Monster::Ids::Mimic)
        ctx.SetMonster(MMAPI::Monster::Ids::Bat);
}

MMAPI::Monster::Hooks::BeforeMonsterSpawn(HandleMonsterSpawn);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

# API: MMAPI::Dungeon::Hooks::BeforeSpawnLadder

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Registers a callback that runs before the game spawns a dungeon ladder.

## Syntax

```cpp
MMAPI::Status BeforeSpawnLadder(
    void(*callback)(MMAPI::Dungeon::SpawnLadderContext&)
);
```

## Context

The callback receives [[MMAPI::Dungeon::SpawnLadderContext|API-MMAPI-Dungeon-SpawnLadderContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.Cancel()` | Prevents the current ladder spawn call from running. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Dungeon::SpawnLadderContext|API-MMAPI-Dungeon-SpawnLadderContext]]. Use `ctx.Cancel()` to prevent the ladder from spawning.

## Usage

```cpp
void HandleSpawnLadder(MMAPI::Dungeon::SpawnLadderContext& ctx)
{
    if (mod_should_block_descent)
        ctx.Cancel();
}

MMAPI::Dungeon::Hooks::BeforeSpawnLadder(HandleSpawnLadder);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

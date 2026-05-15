# API: MMAPI::Animal::SpawnShinyBeads

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Spawns shiny beads from an animal interaction.

## Syntax

```cpp
void SpawnShinyBeads(
    YYTK::CInstance* animal,
    int              amount
);
```

## Parameters

#### animal

The `obj_player_animal` instance from an animal interaction callback.

#### amount

The number of shiny beads to spawn. Values below `1` are clamped to `1`; values above `999` are clamped to `999`.

## Usage

Call this from a player animal interaction callback where the game already provides the animal context.
```cpp
MMAPI::Animal::SpawnShinyBeads(Self, 25);
```

> [!IMPORTANT]
> Requires [[MMAPI::Animal::Enable|API-MMAPI-Animal-Enable]] to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, the function returns without spawning beads.

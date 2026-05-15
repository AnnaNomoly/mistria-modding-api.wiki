# API: MMAPI::Dungeon::EnterDungeon

Namespace: [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Transitions the player into the dungeon at the specified floor level.

## Syntax

    void EnterDungeon(
        double dungeon_level
    );

## Parameters

#### dungeon_level

The dungeon floor level to enter.

## Return Value

This function does not return a value. If the status effect manager context has not been registered, the function returns without entering the dungeon.

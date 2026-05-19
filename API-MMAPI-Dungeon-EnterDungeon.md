# API: MMAPI::Dungeon::EnterDungeon

> [[API Reference|API-Reference]] / [[MMAPI::Dungeon|API-MMAPI-Dungeon]]

Transitions the player into the dungeon at the specified floor level.

## Syntax

    void EnterDungeon(
        double dungeon_level
    );

## Parameters

#### dungeon_level

The dungeon floor level to enter.

## Return Value

This function does not return a value.

If `MMAPI::Dungeon` is not enabled, or if MMAPI cannot resolve Ari's live instance context, the function returns without entering the dungeon.

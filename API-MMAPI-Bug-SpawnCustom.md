# API: MMAPI::Bug::SpawnCustom

> [[API Reference|API-Reference]] / [[MMAPI::Bug|API-MMAPI-Bug]]

Spawns a bug at the given room coordinates and overrides its item ID during the bug's setup script. MMAPI resolves Ari's GML calling context, so callers do not need to pass Self/Other.

## Syntax

```cpp
YYTK::RValue SpawnCustom(int x_coord, int y_coord, int bug_item_id);
```

## Parameters

`x_coord`
: The X coordinate at which to spawn the bug.

`y_coord`
: The Y coordinate at which to spawn the bug.

`bug_item_id`
: The item ID to apply to the bug during its setup call.

## Usage

```cpp
YYTK::RValue bug = MMAPI::Bug::SpawnCustom(320, 240, custom_bug_item_id);
```

> [!IMPORTANT]
> Requires [[MMAPI::Bug::Enable|API-MMAPI-Bug-Enable]] to have been called (MMAPI installs the bug setup hook that injects the requested item ID), and `obj_ari` to have been registered (happens automatically once Ari ticks after game-load).

## Return Value

The spawned bug as an `RValue`, or undefined if Ari context is unavailable or the spawn failed (in which case the pending item-ID override is cleared automatically).

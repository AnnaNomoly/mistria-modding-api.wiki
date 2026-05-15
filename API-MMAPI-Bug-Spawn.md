# API: MMAPI::Bug::Spawn

> [[API Reference|API-Reference]] / [[MMAPI::Bug|API-MMAPI-Bug]]

Spawns a bug at the given room coordinates. MMAPI resolves Ari's GML calling context, so callers do not need to pass Self/Other.

## Syntax

```cpp
YYTK::RValue Spawn(int x_coord, int y_coord);
```

## Parameters

`x_coord`
: The X coordinate at which to spawn the bug.

`y_coord`
: The Y coordinate at which to spawn the bug.

## Usage

```cpp
YYTK::RValue bug = MMAPI::Bug::Spawn(145, 128);
```

> [!IMPORTANT]
> Requires [[MMAPI::Bug::Enable|API-MMAPI-Bug-Enable]] to have been called, and `obj_ari` to have been registered (happens automatically once Ari ticks after game-load).

## Return Value

Returns the spawned bug as a `YYTK::RValue`, or undefined if the Ari context is unavailable.

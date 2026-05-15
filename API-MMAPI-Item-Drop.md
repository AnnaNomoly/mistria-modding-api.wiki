# API: MMAPI::Item::Drop

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Drops an item into the current room at the given room coordinates. MMAPI uses Ari's live game context, so callers do not need to pass Self/Other.

## Syntax

```cpp
void Drop(int item_id, double x, double y);
```

## Parameters

#### item_id

The item ID to drop.

#### x

The X room coordinate.

#### y

The Y room coordinate.

## Usage

```cpp
MMAPI::Item::Drop(item_id, 320.0, 240.0);
```

> [!IMPORTANT]
> Requires [[MMAPI::Item::Enable|API-MMAPI-Item-Enable]] to have been called, and `obj_ari` to have been registered (happens automatically once Ari ticks at least once after game-load, i.e. the player has loaded a save and the world is running).

## Return Value

This function does not return a value. If the required context is unavailable or the item ID is invalid, it silently no-ops.

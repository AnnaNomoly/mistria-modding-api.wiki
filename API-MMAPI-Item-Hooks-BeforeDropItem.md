# API: MMAPI::Item::Hooks::BeforeDropItem

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs before the game's `drop_item` script. The script's `Arguments[0]` can be any of three shapes:

- A single live-item **struct** with an `item_id` member,
- An **array** of such structs (bulk drop),
- A raw **numeric** item_id.

The context's helpers handle all three transparently, callbacks don't need to inspect the shape themselves.

## Syntax

```cpp
MMAPI::Status BeforeDropItem(
    void(*callback)(MMAPI::Item::DropItemContext&)
);
```

## Context

The callback receives [[MMAPI::Item::DropItemContext|API-MMAPI-Item-DropItemContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.IsItem(item_id)` | Returns true if the drop refers to that item ID across supported argument shapes. |
| `ctx.IsItem(internal_name)` | Returns true if the drop refers to that internal item name. |
| `ctx.SetItem(item_id)` | Replaces the dropped item on the non-array path. |
| `ctx.SetItem(internal_name)` | Replaces the dropped item by internal name on the non-array path. |
| `ctx.Drop(item_id, x, y)` | Issues an additional drop using this hook fire's `Self` and `Other`. |
| `ctx.Drop(internal_name, x, y)` | Issues an additional drop by internal item name. |

## Parameters

`callback`
: A function called with a mutable [[MMAPI::Item::DropItemContext|API-MMAPI-Item-DropItemContext]].

## Usage

```cpp
void HandleDropItem(MMAPI::Item::DropItemContext& ctx)
{
    if (!ctx.IsItem("ore_stone"))
        return;

    // Issue a bonus glowstone drop at the same conceptual location.
    int floor = MMAPI::Dungeon::GetFloorNumber();
    const char* glowstone = (floor < 20)  ? "glow_stone_tiny"
                          : (floor < 40)  ? "glow_stone_small"
                          : (floor < 60)  ? "glow_stone_medium"
                          : (floor < 80)  ? "glow_stone_large"
                                          : "glow_stone_giant";

    auto position = MMAPI::Player::GetPosition();
    if (position.has_value())
        ctx.Drop(glowstone, position->x, position->y);
}

MMAPI::Item::Hooks::BeforeDropItem(HandleDropItem);
```

> [!WARNING]
> `ctx.Drop(...)` re-invokes `drop_item`, which re-enters this hook. Guard against unbounded recursion in your callback (e.g. only call `Drop` when an upstream item matches, not for any/every drop).

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

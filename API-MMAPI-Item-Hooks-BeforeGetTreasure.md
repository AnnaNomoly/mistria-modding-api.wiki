# API: MMAPI::Item::Hooks::BeforeGetTreasure

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs before the game's `get_treasure_from_distribution` script. The wrapper resolves the originating object from the script's Self (preferred) or Other, both null-guarded and checked for an `object_id` struct member, so callbacks can identify the chest/container without dealing with Self/Other plumbing themselves.

## Syntax

```cpp
MMAPI::Status BeforeGetTreasure(
    void(*callback)(MMAPI::Item::GetTreasureContext&)
);
```

## Context

The callback receives [[MMAPI::Item::GetTreasureContext|API-MMAPI-Item-GetTreasureContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetObjectId()` | Returns the source object ID, or `-1` if unavailable. |
| `ctx.GetObjectName()` | Returns the source object's internal name, or an empty string view if unavailable. |

## Parameters

`callback`
: A function called with a [[MMAPI::Item::GetTreasureContext|API-MMAPI-Item-GetTreasureContext]]. Use `ctx.GetObjectId()` to read the resolved object id (or `-1` if neither Self nor Other exposed one), and `ctx.GetObjectName()` to read its internal name (e.g. `"obj_dungeon_treasure_chest"`), resolved via [[MMAPI::Object::GetInternalName|API-MMAPI-Object-GetInternalName]]. The name view is empty if the id is `-1` or the name could not be resolved.

## Usage

```cpp
static const std::unordered_set<std::string> dungeon_chest_names = {
    "obj_dungeon_treasure_chest",
    "obj_dungeon_treasure_chest_milestone",
};

void HandleBeforeGetTreasure(MMAPI::Item::GetTreasureContext& ctx)
{
    if (dungeon_chest_names.contains(std::string(ctx.GetObjectName())))
        GenerateCustomTreasureChestLoot(ctx.GetObjectId());
}

MMAPI::Item::Hooks::BeforeGetTreasure(HandleBeforeGetTreasure);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

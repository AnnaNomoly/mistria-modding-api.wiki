# API: MMAPI::Instance::Hooks::BeforeAttemptInteract

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Registers a callback that runs before the game's `attempt_interact` script, the script that fires when the player attempts to interact with any object derived from `par_interactable` (dragonshrines, dungeon elevators, dungeon ladders, etc.). Lets a mod read which interactable currently has focus and update its own state accordingly.

## Syntax

```cpp
MMAPI::Status BeforeAttemptInteract(
    void(*callback)(MMAPI::Instance::AttemptInteractContext&)
);
```

## Context

The callback receives [[MMAPI::Instance::AttemptInteractContext|API-MMAPI-Instance-AttemptInteractContext]].

| Function | Usage |
| -------- | ----- |
| `ctx.GetSelf()` | Returns the interactable instance whose `attempt_interact` script is running. |
| `ctx.GetObjectName()` | Returns the GameMaker object name for that interactable, or an empty string view if unavailable. |

## Parameters

`callback`
: A function called with a [[MMAPI::Instance::AttemptInteractContext|API-MMAPI-Instance-AttemptInteractContext]]. Use `ctx.GetSelf()` to read the interactable instance and `ctx.GetObjectName()` to read its GameMaker object name. `GetObjectName()` returns an empty `string_view` if the instance, its object, or its name pointer is unavailable.

## Usage

> Enum: [[MMAPI::Location::Ids|API-MMAPI-Location-Ids]]

```cpp
void HandleAttemptInteract(MMAPI::Instance::AttemptInteractContext& ctx)
{
    dragonshrine_focused      = false;
    dungeon_elevator_focused  = false;
    dungeon_ladder_focused    = false;

    std::string_view name = ctx.GetObjectName();
    if (name == "obj_dungeon_ladder_down")
        dungeon_ladder_focused = (MMAPI::Dungeon::GetFloorNumber() != 0);
    else if (name == "obj_dungeon_elevator")
        dungeon_elevator_focused = dungeon_lift_is_disabled;
    else if (name == "obj_dragonshrine"
        && MMAPI::Location::IsCurrentLocation(MMAPI::Location::Ids::Farm))
        dragonshrine_focused = true;
}

MMAPI::Instance::Hooks::BeforeAttemptInteract(HandleAttemptInteract);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

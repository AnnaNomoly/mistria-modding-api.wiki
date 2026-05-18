# API: MMAPI::Instance::Hooks::OnObjectCall

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Registers a callback that fires once per active-game tick for instances of the given game object.

## Syntax

> Enum: [[MMAPI::Instance::Objects|API-MMAPI-Instance-Objects]]

```cpp
MMAPI::Status OnObjectCall(
    MMAPI::Instance::Objects object,
    void(*callback)(YYTK::CInstance* self)
);

MMAPI::Status OnObjectCall(
    const char* object_name,
    void(*callback)(YYTK::CInstance* self)
);
```

## Parameters

`object` / `object_name`
: The game object to subscribe to. Use [[Objects|API-MMAPI-Instance-Objects]] for the typed overload, or pass a raw `obj_*` name string for objects not in the enum.

`callback`
: A function called with the live instance on each active-game tick. MMAPI skips paused-game ticks automatically. The callback starts after [[MMAPI::Game::Hooks::AfterGameActive|API-MMAPI-Game-Hooks-AfterGameActive]] has fired for the current session.

## Usage

> Enum: [[MMAPI::Instance::Objects|API-MMAPI-Instance-Objects]]

```cpp
void HandleAri(YYTK::CInstance* self)
{
    // Per-tick logic for Ari.
}

void HandleFarmBell(YYTK::CInstance* self)
{
    // Per-tick logic for the farm bell.
}

MMAPI::Instance::Hooks::OnObjectCall(MMAPI::Instance::Objects::Ari, HandleAri);
MMAPI::Instance::Hooks::OnObjectCall(MMAPI::Instance::Objects::FarmBell, HandleFarmBell);
```

## Return Value

`MMAPI::Status::Success` if the callback was registered; `MMAPI::Status::AlreadyRegistered` if a callback for this object is already registered; otherwise `MMAPI::Status::InvalidParameter`.

## Notes

`OnObjectCall` does not run public callbacks during the save-load transition before the game becomes active.

This gating exists because object instances can tick while the world is still unsettled during load. Calling room-context GML helpers in that transition can crash the runner, including failures like `asset_has_tags(undefined, ...)`.

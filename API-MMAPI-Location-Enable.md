# API: MMAPI::Location::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Location|API-MMAPI-Location]]

Activates Location utility functions and installs the game hooks they depend on:

- A setup-time handler that builds GM-room <-> location-id lookup maps from `__location_id__` (skipping `dungeon`, whose `location_id_to_gm_room` conversion is procedural and unsafe to call).
- A hook on `goto_gm_room` that tracks the player's current GM room from `Result.gm_room`.

[[TryGetCurrentLocation|API-MMAPI-Location-TryGetCurrentLocation]] reads from these maps to resolve the current location. It uses the hook-tracked room when available and falls back to GameMaker's `room` built-in plus `room_get_name` when the hook has not observed a transition yet, such as immediately after loading a save.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Location::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.

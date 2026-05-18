# API: MMAPI::NPC::Enable

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Activates NPC utility functions. Eagerly installs every NPC script hook used by Hooks::* registrars (`add_heart_points`, `receive_gift`, `find_npc_blip_noise`, and `request_activity`).

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::NPC::Enable();
```

Registering an NPC hook enables the namespace automatically. `SetActivityOverride` also requires `NPC::Enable()` because it depends on the activity hook being installed.

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.

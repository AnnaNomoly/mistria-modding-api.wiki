# API: MMAPI::Bug::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Bug|API-MMAPI-Bug]]

Activates Bug utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[Spawn|API-MMAPI-Bug-Spawn]] and [[SpawnCustom|API-MMAPI-Bug-SpawnCustom]]. Registering [[Hooks::AfterBugSpawn|API-MMAPI-Bug-Hooks-AfterBugSpawn]] enables automatically for you.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Bug::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.

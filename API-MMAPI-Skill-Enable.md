# API: MMAPI::Skill::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Skill|API-MMAPI-Skill]]

Enables Skill utility functions.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from `ModuleInitialize`, after `MMAPI::Initialize`, before using [[GainExperience|API-MMAPI-Skill-GainExperience]].

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Skill::Enable();
```

## Dependencies

`Skill::Enable()` enables [[MMAPI::Instance|API-MMAPI-Instance-Enable]] so it can resolve Ari's context when granting experience.

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency status.

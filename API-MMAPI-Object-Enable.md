# API: MMAPI::Object::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Activates Object utility hooks. Eagerly installs the write_furniture_to_location and erase_object_renderer script hooks used by Hooks::AfterFurniturePlaced and Hooks::AfterObjectErased. Object's pure utility functions (GetObjectId, GetTopLeftPosition, etc.) do NOT require Enable(), they work standalone.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Object::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.

# API: MMAPI::Animal::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Activates Animal utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use:

- [[GetAllAnimals|API-MMAPI-Animal-GetAllAnimals]] / [[GetAnimalCount|API-MMAPI-Animal-GetAnimalCount]]
- [[SpawnShinyBeads|API-MMAPI-Animal-SpawnShinyBeads]]

Other Animal utilities operate on data you already pass in (`HasBeenPet`, `GetHeartPoints`, etc.) and do not require `Enable()`.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Animal::Enable();
```

> [!TIP]
> `Animal::Enable()` cascades to `Instance::Enable()`. Registering an `MMAPI::Animal::Hooks::*` callback enables automatically Animal for you, so the explicit call is only needed if you want to use utility functions without registering any hooks.

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.

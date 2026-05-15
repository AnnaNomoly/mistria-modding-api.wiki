# API: MMAPI::Archaeology::Enable

Enables Archaeology hooks.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from `ModuleInitialize`, after `MMAPI::Initialize`, if your mod needs Archaeology hooks.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Archaeology::Enable();
```

Registering [`Hooks::AfterChooseRandomArtifact`](API-MMAPI-Archaeology-Hooks-AfterChooseRandomArtifact.md) also enables Archaeology automatically.

## Installed Hooks

`Archaeology::Enable()` installs the `choose_random_artifact@Archaeology@Archaeology` hook used by [`AfterChooseRandomArtifact`](API-MMAPI-Archaeology-Hooks-AfterChooseRandomArtifact.md).

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing hook-install status.

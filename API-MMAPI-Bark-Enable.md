# API: MMAPI::Bark::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Bark|API-MMAPI-Bark]]

Activates Bark utility functions. Installs the `BarkEmitter` hook so MMAPI can resolve the live BarkEmitter when emitting barks. Cascades to [[MMAPI::Instance::Enable|API-MMAPI-Instance-Enable]] so the `obj_ari` instance is available.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Most mods get Bark's infrastructure automatically through [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]], which cascades to `Bark::Enable()`. Call this directly only if you specifically need bark functionality without enabling Player.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Bark::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.

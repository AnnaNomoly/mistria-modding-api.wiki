# API: MMAPI::Instance::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Activates the EVENT_OBJECT_CALL dispatcher used by Instance hooks and other modules' `Enable()`.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Most mods get `Instance::Enable()` automatically, every module that depends on it cascades to it, and `Instance::Hooks::OnObjectCall` enables automatically on first registration. Call this directly only if you want explicit control.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Instance::Enable();
```

What it does:

- Auto-captures known game-object instances (e.g. `obj_ari`) on each object tick.
- Skips paused-game ticks before dispatching.
- Tracks active-game state so public object callbacks do not run during the save-load transition.
- Dispatches per-object callbacks registered via [[Instance::Hooks::OnObjectCall|API-MMAPI-Instance-Hooks-OnObjectCall]].
- Installs the `attempt_interact` script hook used by [[Instance::Hooks::BeforeAttemptInteract|API-MMAPI-Instance-Hooks-BeforeAttemptInteract]].

## Return Value

`MMAPI::Status::Success` if the dispatcher is installed (or already was); otherwise an MMAPI error status.

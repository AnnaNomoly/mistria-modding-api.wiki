# API: MMAPI::Anchor::Hooks::BeforeBeginStep

> [[API Reference|API-Reference]] / [[MMAPI::Anchor|API-MMAPI-Anchor]]

Registers a callback that runs before each Anchor `on_begin_step`, the game's per-frame world physics tick. Fires roughly 60 times per second.

## Syntax

```cpp
MMAPI::Status BeforeBeginStep(void(*callback)());
```

## Parameters

`callback`
: A parameterless function called every frame before the game's begin-step. The callback receives no context; use it for per-frame state updates such as applying sprite overrides to tracked instances or animating mod-owned effects.

## Usage

```cpp
void HandleBeginStep()
{
    // Per-frame state updates.
}

MMAPI::Anchor::Hooks::BeforeBeginStep(HandleBeginStep);
```

## Return Value

`MMAPI::Status::Success` if the hook was installed; `MMAPI::Status::AlreadyRegistered` if a callback is already registered; otherwise an MMAPI error status.

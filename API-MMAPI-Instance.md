# API: MMAPI::Instance

Contains object instance helpers and interaction hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Instance::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [[MMAPI::Instance::Enable|API-MMAPI-Instance-Enable]]

### Types And Contexts

- [[MMAPI::Instance::AttemptInteractContext|API-MMAPI-Instance-AttemptInteractContext]]
- [[MMAPI::Instance::InteractContext|API-MMAPI-Instance-InteractContext]]
- [[MMAPI::Instance::Objects|API-MMAPI-Instance-Objects]]

### Hooks

- [[MMAPI::Instance::Hooks::BeforeAttemptInteract|API-MMAPI-Instance-Hooks-BeforeAttemptInteract]]
- [[MMAPI::Instance::Hooks::BeforeInteract|API-MMAPI-Instance-Hooks-BeforeInteract]]
- [[MMAPI::Instance::Hooks::OnObjectCall|API-MMAPI-Instance-Hooks-OnObjectCall]]

### Functions

- [[MMAPI::Instance::IsNamed|API-MMAPI-Instance-IsNamed]]


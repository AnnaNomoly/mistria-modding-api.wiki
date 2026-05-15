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

- [`MMAPI::Instance::Enable`](API-MMAPI-Instance-Enable.md)

### Types And Contexts

- [`MMAPI::Instance::AttemptInteractContext`](API-MMAPI-Instance-AttemptInteractContext.md)
- [`MMAPI::Instance::InteractContext`](API-MMAPI-Instance-InteractContext.md)
- [`MMAPI::Instance::Objects`](API-MMAPI-Instance-Objects.md)

### Hooks

- [`MMAPI::Instance::Hooks::BeforeAttemptInteract`](API-MMAPI-Instance-Hooks-BeforeAttemptInteract.md)
- [`MMAPI::Instance::Hooks::BeforeInteract`](API-MMAPI-Instance-Hooks-BeforeInteract.md)
- [`MMAPI::Instance::Hooks::OnObjectCall`](API-MMAPI-Instance-Hooks-OnObjectCall.md)

### Functions

- [`MMAPI::Instance::IsNamed`](API-MMAPI-Instance-IsNamed.md)


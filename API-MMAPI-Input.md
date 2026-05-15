# API: MMAPI::Input

Contains input polling helpers and hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Input::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Input::Enable`](API-MMAPI-Input-Enable.md)

### Types And Contexts

- [`MMAPI::Input::CheckValueContext`](API-MMAPI-Input-CheckValueContext.md)
- [`MMAPI::Input::TakePressContext`](API-MMAPI-Input-TakePressContext.md)

### Hooks

- [`MMAPI::Input::Hooks::AfterTakePress`](API-MMAPI-Input-Hooks-AfterTakePress.md)
- [`MMAPI::Input::Hooks::BeforeCheckValue`](API-MMAPI-Input-Hooks-BeforeCheckValue.md)

### Functions

- [`MMAPI::Input::GamepadButtonCheckPressed`](API-MMAPI-Input-GamepadButtonCheckPressed.md)
- [`MMAPI::Input::GamepadIsConnected`](API-MMAPI-Input-GamepadIsConnected.md)
- [`MMAPI::Input::GetFirstConnectedGamepadSlot`](API-MMAPI-Input-GetFirstConnectedGamepadSlot.md)
- [`MMAPI::Input::KeyboardCheckPressed`](API-MMAPI-Input-KeyboardCheckPressed.md)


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

- [[MMAPI::Input::Enable|API-MMAPI-Input-Enable]]

### Types And Contexts

- [[MMAPI::Input::Actions|API-MMAPI-Input-Actions]]
- [[MMAPI::Input::CheckValueContext|API-MMAPI-Input-CheckValueContext]]
- [[MMAPI::Input::Keybind|API-MMAPI-Input-Keybind]]
- [[MMAPI::Input::TakePressContext|API-MMAPI-Input-TakePressContext]]

### Hooks

- [[MMAPI::Input::Hooks::AfterTakePress|API-MMAPI-Input-Hooks-AfterTakePress]]
- [[MMAPI::Input::Hooks::BeforeCheckValue|API-MMAPI-Input-Hooks-BeforeCheckValue]]

### Functions

- [[MMAPI::Input::GamepadButtonCheck|API-MMAPI-Input-GamepadButtonCheck]]
- [[MMAPI::Input::GamepadButtonCheckPressed|API-MMAPI-Input-GamepadButtonCheckPressed]]
- [[MMAPI::Input::GamepadIsConnected|API-MMAPI-Input-GamepadIsConnected]]
- [[MMAPI::Input::GetFirstConnectedGamepadSlot|API-MMAPI-Input-GetFirstConnectedGamepadSlot]]
- [[MMAPI::Input::IsKeybindDown|API-MMAPI-Input-IsKeybindDown]]
- [[MMAPI::Input::IsKeybindPressed|API-MMAPI-Input-IsKeybindPressed]]
- [[MMAPI::Input::KeyboardCheck|API-MMAPI-Input-KeyboardCheck]]
- [[MMAPI::Input::KeyboardCheckPressed|API-MMAPI-Input-KeyboardCheckPressed]]
- [[MMAPI::Input::TryParseKeybind|API-MMAPI-Input-TryParseKeybind]]


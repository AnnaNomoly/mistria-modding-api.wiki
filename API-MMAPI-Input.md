# API: MMAPI::Input

Contains typed keybind helpers and input hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Input::Enable()` before registering or using hooks. Hook registration enables the namespace automatically.

The pull-style keybind helpers (`TryParseKeybind`, `IsKeybindPressed`, and `IsKeybindDown`) do not require `Enable()`.

## Pages

### Setup

- [[MMAPI::Input::Enable|API-MMAPI-Input-Enable]]

### Types And Contexts

- [[MMAPI::Input::Actions|API-MMAPI-Input-Actions]]
- [[MMAPI::Input::CheckValueContext|API-MMAPI-Input-CheckValueContext]]
- [[MMAPI::Input::GamepadButtons|API-MMAPI-Input-GamepadButtons]]
- [[MMAPI::Input::Keybind|API-MMAPI-Input-Keybind]]
- [[MMAPI::Input::KeyboardKeys|API-MMAPI-Input-KeyboardKeys]]
- [[MMAPI::Input::TakePressContext|API-MMAPI-Input-TakePressContext]]

### Hooks

- [[MMAPI::Input::Hooks::AfterTakePress|API-MMAPI-Input-Hooks-AfterTakePress]]
- [[MMAPI::Input::Hooks::BeforeCheckValue|API-MMAPI-Input-Hooks-BeforeCheckValue]]

### Functions

- [[MMAPI::Input::IsKeybindDown|API-MMAPI-Input-IsKeybindDown]]
- [[MMAPI::Input::IsKeybindPressed|API-MMAPI-Input-IsKeybindPressed]]
- [[MMAPI::Input::Keybind::TryToString|API-MMAPI-Input-Keybind-TryToString]]
- [[MMAPI::Input::TryParseKeybind|API-MMAPI-Input-TryParseKeybind]]


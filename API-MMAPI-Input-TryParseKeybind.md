# API: MMAPI::Input::TryParseKeybind

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Parses a keybind name into a runtime keybind.

## Syntax

```cpp
std::optional<MMAPI::Input::Keybind> TryParseKeybind(std::string_view name);
```

## Parameters

#### name

The keybind name to parse. Names are case-sensitive and should use uppercase.

## Usage

```cpp
auto keybind = MMAPI::Input::TryParseKeybind("GAMEPAD_A");
if (keybind && MMAPI::Input::IsKeybindPressed(*keybind))
{
    MMAPI::Log::Info("Activated.");
}
```

## Return Value

A `Keybind` when the name matches a known keyboard key or gamepad button; otherwise `std::nullopt`.

## Notes

Keyboard examples include `"F1"`, `"A"`, `"NUMPAD_0"`, `"INSERT"`, `"PAGE_UP"`, and `"CAPS_LOCK"`. Gamepad examples include `"GAMEPAD_A"`, `"GAMEPAD_START"`, and `"GAMEPAD_DPAD_UP"`.

For compile-time-known bindings, construct [[Keybind|API-MMAPI-Input-Keybind]] directly from [[KeyboardKeys|API-MMAPI-Input-KeyboardKeys]] or [[GamepadButtons|API-MMAPI-Input-GamepadButtons]].

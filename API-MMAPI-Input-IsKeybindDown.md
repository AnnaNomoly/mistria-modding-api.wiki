# API: MMAPI::Input::IsKeybindDown

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Returns whether a parsed keybind is currently held down.

## Syntax

```cpp
bool IsKeybindDown(const MMAPI::Input::Keybind& keybind);
```

## Parameters

#### keybind

The parsed keybind to check.

## Usage

```cpp
auto keybind = MMAPI::Input::TryParseKeybind("F10");
if (keybind && MMAPI::Input::IsKeybindDown(*keybind))
{
    MMAPI::Log::Info("Held.");
}
```

## Return Value

`true` if the keybind is valid and currently held down; otherwise `false`.

## Notes

For gamepad keybinds, MMAPI uses the first connected gamepad slot.

# API: MMAPI::Input::IsKeybindPressed

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Returns whether a parsed keybind was pressed this frame.

## Syntax

```cpp
bool IsKeybindPressed(const MMAPI::Input::Keybind& keybind);
```

## Parameters

#### keybind

The parsed keybind to check.

## Usage

```cpp
auto keybind = MMAPI::Input::TryParseKeybind("F10");
if (keybind && MMAPI::Input::IsKeybindPressed(*keybind))
{
    MMAPI::Log::Info("Pressed.");
}
```

## Return Value

`true` if the keybind is valid and was pressed this frame; otherwise `false`.

## Notes

For gamepad keybinds, MMAPI uses the first connected gamepad slot.

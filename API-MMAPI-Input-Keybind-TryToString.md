# API: MMAPI::Input::Keybind::TryToString

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]] / [[Keybind|API-MMAPI-Input-Keybind]]

Returns the canonical config name for a keybind.

## Syntax

```cpp
std::optional<std::string> TryToString() const;
```

## Usage

```cpp
auto keybind = MMAPI::Input::TryParseKeybind("GAMEPAD_A");

if (keybind)
{
    auto name = keybind->TryToString();
    if (name)
        MMAPI::Log::Info("Configured keybind: %s", name->c_str());
}
```

## Return Value

The canonical keybind name, such as `"F10"` or `"GAMEPAD_A"`, when the keybind code matches a known keyboard key or gamepad button. Otherwise returns `std::nullopt`.

## Notes

This is useful when echoing parsed config values in logs, notifications, or debug overlays.

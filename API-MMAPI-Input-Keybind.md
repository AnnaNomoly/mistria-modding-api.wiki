# API: MMAPI::Input::Keybind

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Stores a parsed keyboard key or gamepad button.

## Syntax

```cpp
struct Keybind
{
    int  code = -1;
    bool is_gamepad = false;

    constexpr Keybind() = default;
    constexpr Keybind(MMAPI::Input::KeyboardKeys key);
    constexpr Keybind(MMAPI::Input::GamepadButtons button);

    bool IsValid() const;
    std::optional<std::string> TryToString() const;
};
```

## Members

#### code

Either a Win32 virtual-key code or a GameMaker gamepad button code.

#### is_gamepad

When `true`, `code` is a gamepad button. When `false`, `code` is a keyboard key.

## Usage

```cpp
auto keybind = MMAPI::Input::TryParseKeybind("F10");
if (keybind && MMAPI::Input::IsKeybindPressed(*keybind))
{
    MMAPI::Log::Info("Pressed F10.");
}
```

```cpp
MMAPI::Input::Keybind key(MMAPI::Input::KeyboardKeys::F10);
MMAPI::Input::Keybind button(MMAPI::Input::GamepadButtons::GAMEPAD_A);
```

## Methods

`IsValid()` returns `true` if the keybind was resolved to a known key or button.

[[TryToString|API-MMAPI-Input-Keybind-TryToString]] returns the canonical config name for a known key or button, such as `"F10"` or `"GAMEPAD_A"`.

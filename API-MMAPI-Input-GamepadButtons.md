# API: MMAPI::Input::GamepadButtons

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Strongly typed gamepad button codes for constructing `MMAPI::Input::Keybind` values directly.

## Syntax

```cpp
enum class GamepadButtons : int
{
    GAMEPAD_A,
    GAMEPAD_B,
    GAMEPAD_X,
    GAMEPAD_Y,
    GAMEPAD_LEFT_SHOULDER,
    GAMEPAD_RIGHT_SHOULDER,
    GAMEPAD_LEFT_TRIGGER,
    GAMEPAD_RIGHT_TRIGGER,
    GAMEPAD_SELECT,
    GAMEPAD_START,
    GAMEPAD_LEFT_STICK,
    GAMEPAD_RIGHT_STICK,
    GAMEPAD_DPAD_UP,
    GAMEPAD_DPAD_DOWN,
    GAMEPAD_DPAD_LEFT,
    GAMEPAD_DPAD_RIGHT,
};
```

## Usage

```cpp
MMAPI::Input::Keybind button(MMAPI::Input::GamepadButtons::GAMEPAD_A);

if (MMAPI::Input::IsKeybindPressed(button))
{
    MMAPI::Log::Info("Gamepad A pressed.");
}
```

## Notes

Values match GameMaker's gamepad button constants. `IsKeybindPressed` and `IsKeybindDown` automatically use the first connected gamepad slot for gamepad keybinds.

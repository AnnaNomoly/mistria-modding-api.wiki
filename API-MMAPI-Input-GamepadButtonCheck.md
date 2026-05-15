# API: MMAPI::Input::GamepadButtonCheck

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Returns whether a gamepad button is currently held down.

## Syntax

```cpp
bool GamepadButtonCheck(int gamepad_slot, int button);
```

## Parameters

#### gamepad_slot

The gamepad slot to check.

#### button

The GameMaker gamepad button constant to check.

## Usage

```cpp
int slot = MMAPI::Input::GetFirstConnectedGamepadSlot();
if (slot >= 0 && MMAPI::Input::GamepadButtonCheck(slot, 0x8001))
{
    MMAPI::Log::Info("Gamepad A is held.");
}
```

## Return Value

`true` if the button is held down; otherwise `false`.

## Notes

Use [[MMAPI::Input::GamepadButtonCheckPressed|API-MMAPI-Input-GamepadButtonCheckPressed]] for press-edge behavior.

# API: MMAPI::Input::GamepadButtonCheckPressed

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Returns whether a gamepad button was pressed this frame.

## Syntax

```cpp
bool GamepadButtonCheckPressed(
    int gamepad_slot,
    int button
);
```

## Parameters

#### gamepad_slot

The gamepad slot to check.

#### button

The GameMaker gamepad button constant to check.

## Usage

```cpp
if (MMAPI::Input::GamepadButtonCheckPressed(0, gp_face1))
{
    // Handle the button press.
}
```

## Return Value

Returns `true` if the button was pressed this frame; otherwise, returns `false`.

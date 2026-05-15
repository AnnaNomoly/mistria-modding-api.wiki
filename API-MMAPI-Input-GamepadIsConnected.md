# API: MMAPI::Input::GamepadIsConnected

Returns whether a gamepad is connected in the given slot.

## Syntax

```cpp
bool GamepadIsConnected(
    int gamepad_slot
);
```

## Parameters

#### gamepad_slot

The gamepad slot to check.

## Usage

```cpp
if (MMAPI::Input::GamepadIsConnected(0))
{
    // Slot 0 has a connected gamepad.
}
```

## Return Value

Returns `true` if a gamepad is connected in the given slot; otherwise, returns `false`.

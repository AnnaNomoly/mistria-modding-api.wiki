# API: MMAPI::Input::GetFirstConnectedGamepadSlot

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Returns the first connected gamepad slot.

## Syntax

```cpp
int GetFirstConnectedGamepadSlot();
```

## Usage

```cpp
int slot = MMAPI::Input::GetFirstConnectedGamepadSlot();
if (slot != -1)
{
    // Use the connected gamepad slot.
}
```

## Return Value

Returns the first connected gamepad slot from `0` through `11`, or `-1` if no gamepad is connected.

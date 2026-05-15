# API: MMAPI::Input::KeyboardCheck

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Returns whether a keyboard key is currently held down.

## Syntax

```cpp
bool KeyboardCheck(int key);
```

## Parameters

#### key

The GameMaker virtual key code to check.

## Usage

```cpp
if (MMAPI::Input::KeyboardCheck(VK_SHIFT))
{
    MMAPI::Log::Info("Shift is held.");
}
```

## Return Value

`true` if the key is held down; otherwise `false`.

## Notes

Use [[MMAPI::Input::KeyboardCheckPressed|API-MMAPI-Input-KeyboardCheckPressed]] for press-edge behavior that fires once when the key is pressed.

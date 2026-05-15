# API: MMAPI::Input::KeyboardCheckPressed

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Returns whether a keyboard key was pressed this frame.

## Syntax

```cpp
bool KeyboardCheckPressed(
    int key
);
```

## Parameters

#### key

The GameMaker virtual key code to check.

## Usage

```cpp
if (MMAPI::Input::KeyboardCheckPressed(VK_F10))
{
    // Handle F10.
}
```

## Return Value

Returns `true` if the key was pressed this frame; otherwise, returns `false`.

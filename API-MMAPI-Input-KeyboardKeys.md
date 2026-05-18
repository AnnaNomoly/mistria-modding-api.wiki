# API: MMAPI::Input::KeyboardKeys

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Strongly typed keyboard key codes for constructing `MMAPI::Input::Keybind` values directly.

## Syntax

```cpp
enum class KeyboardKeys : int
{
    F1, F2, F3, F4, F5, F6, F7, F8, F9, F10, F11, F12,

    NUMPAD_0, NUMPAD_1, NUMPAD_2, NUMPAD_3, NUMPAD_4,
    NUMPAD_5, NUMPAD_6, NUMPAD_7, NUMPAD_8, NUMPAD_9,

    DIGIT_0, DIGIT_1, DIGIT_2, DIGIT_3, DIGIT_4,
    DIGIT_5, DIGIT_6, DIGIT_7, DIGIT_8, DIGIT_9,

    A, B, C, D, E, F, G, H, I, J, K, L, M,
    N, O, P, Q, R, S, T, U, V, W, X, Y, Z,

    SHIFT, CTRL, ALT,

    ARROW_UP, ARROW_DOWN, ARROW_LEFT, ARROW_RIGHT,

    SPACE, ENTER, ESCAPE, TAB, BACKSPACE,
    INSERT, DELETE, HOME, PAGE_UP, PAGE_DOWN,

    NUM_LOCK, SCROLL_LOCK, CAPS_LOCK, PAUSE_BREAK,
};
```

## Values

Function keys: `F1` through `F12`.

Numpad keys: `NUMPAD_0` through `NUMPAD_9`.

Top-row digits: `DIGIT_0` through `DIGIT_9`.

Letters: `A` through `Z`.

Modifiers: `SHIFT`, `CTRL`, `ALT`.

Arrows: `ARROW_UP`, `ARROW_DOWN`, `ARROW_LEFT`, `ARROW_RIGHT`.

Navigation and editing: `SPACE`, `ENTER`, `ESCAPE`, `TAB`, `BACKSPACE`, `INSERT`, `DELETE`, `HOME`, `PAGE_UP`, `PAGE_DOWN`.

Lock and miscellaneous keys: `NUM_LOCK`, `SCROLL_LOCK`, `CAPS_LOCK`, `PAUSE_BREAK`.

## Usage

```cpp
MMAPI::Input::Keybind hotkey(MMAPI::Input::KeyboardKeys::F10);

if (MMAPI::Input::IsKeybindPressed(hotkey))
{
    MMAPI::Log::Info("F10 pressed.");
}
```

## Notes

Values match the underlying Win32 virtual-key codes. For user-configurable bindings, prefer [[TryParseKeybind|API-MMAPI-Input-TryParseKeybind]] so config strings can be validated.

When parsed from strings, top-row digits use `"0"` through `"9"` rather than `"DIGIT_0"` through `"DIGIT_9"`.

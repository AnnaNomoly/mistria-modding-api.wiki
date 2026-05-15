# API: MMAPI::Input::CheckValueContext

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Context passed to [[MMAPI::Input::Hooks::BeforeCheckValue|API-MMAPI-Input-Hooks-BeforeCheckValue]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Input::Actions GetAction() const` | Returns the action the game's check_value is about to evaluate. |
| `void SetAction(MMAPI::Input::Actions action)` | Overrides the action passed to the game's check_value script. Useful for input remapping (e.g. swapping direction actions to implement a confusion effect). |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

# API: MMAPI::Player::ToolActionContext

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Context passed to [[MMAPI::Player::Hooks::AfterToolAction|API-MMAPI-Player-Hooks-AfterToolAction]], [[MMAPI::Player::Hooks::BeforeToolAction|API-MMAPI-Player-Hooks-BeforeToolAction]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Player::Tool GetTool() const` | Returns the tool whose AriFsm action just fired. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

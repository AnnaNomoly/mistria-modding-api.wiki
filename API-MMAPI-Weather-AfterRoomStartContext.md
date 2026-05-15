# API: MMAPI::Weather::AfterRoomStartContext

> [[API Reference|API-Reference]] / [[MMAPI::Weather|API-MMAPI-Weather]]

Context passed to [[MMAPI::Weather::Hooks::AfterRoomStart|API-MMAPI-Weather-Hooks-AfterRoomStart]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `YYTK::CInstance* GetSelf() const` | The WeatherManager instance (the script's Self at hook time). |
| `YYTK::CInstance* GetOther() const` | The script's Other at hook time. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

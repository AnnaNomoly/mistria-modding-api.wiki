# API: MMAPI::Calendar::ClockUpdateContext

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Context passed to [[MMAPI::Calendar::Hooks::AfterClockUpdate|API-MMAPI-Calendar-Hooks-AfterClockUpdate]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `int64_t GetOldTime() const` | Returns the clock time (in seconds) captured before the game's update@Clock@Clock script ran. Pair with `MMAPI::Calendar::GetCurrentTimeInSeconds()` inside an AfterClockUpdate callback to compute the per-tick delta (e.g. how much the clock advanced this frame). |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

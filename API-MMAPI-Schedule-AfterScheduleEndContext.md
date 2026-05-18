# API: MMAPI::Schedule::AfterScheduleEndContext

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Context passed to [[MMAPI::Schedule::Hooks::AfterScheduleEnd|API-MMAPI-Schedule-Hooks-AfterScheduleEnd]].

## Methods

```cpp
std::string_view GetScheduleName() const;
```

Returns the schedule name when the game supplied it.

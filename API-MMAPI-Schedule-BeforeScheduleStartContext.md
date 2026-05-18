# API: MMAPI::Schedule::BeforeScheduleStartContext

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Context passed to [[MMAPI::Schedule::Hooks::BeforeScheduleStart|API-MMAPI-Schedule-Hooks-BeforeScheduleStart]].

## Methods

```cpp
std::string_view GetScheduleName() const;
```

Returns the schedule name when the game supplied it.

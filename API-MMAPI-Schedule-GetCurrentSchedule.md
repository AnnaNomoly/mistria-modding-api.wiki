# API: MMAPI::Schedule::GetCurrentSchedule

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Returns the name of an NPC's currently running schedule.

## Syntax

```cpp
std::string GetCurrentSchedule(MMAPI::NPC::Ids npc);
```

## Notes

Returns an empty string if the NPC has no recognized current schedule or the T2 context is not available.

# API: MMAPI::Dates::SetNpcEligibilityOverride

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Overrides whether an NPC is eligible for a specific date.

## Syntax

```cpp
void SetNpcEligibilityOverride(MMAPI::NPC::Ids npc, MMAPI::Dates::Ids date, bool eligible);
```

## Notes

Requires [[MMAPI::Dates::Enable|API-MMAPI-Dates-Enable]]. The override persists until [[MMAPI::Dates::ClearNpcEligibilityOverride|API-MMAPI-Dates-ClearNpcEligibilityOverride]] is called.

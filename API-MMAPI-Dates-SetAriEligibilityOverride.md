# API: MMAPI::Dates::SetAriEligibilityOverride

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Overrides whether Ari is eligible to date an NPC.

## Syntax

```cpp
void SetAriEligibilityOverride(MMAPI::NPC::Ids npc, bool eligible);
```

## Notes

Requires [[MMAPI::Dates::Enable|API-MMAPI-Dates-Enable]]. The override persists until [[MMAPI::Dates::ClearAriEligibilityOverride|API-MMAPI-Dates-ClearAriEligibilityOverride]] is called.

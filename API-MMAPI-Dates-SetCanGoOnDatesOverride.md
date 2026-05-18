# API: MMAPI::Dates::SetCanGoOnDatesOverride

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Overrides the NPC-level "can go on dates" gate.

## Syntax

```cpp
void SetCanGoOnDatesOverride(MMAPI::NPC::Ids npc, bool can_go);
```

## Notes

Requires [[MMAPI::Dates::Enable|API-MMAPI-Dates-Enable]]. This is separate from [[MMAPI::Dates::SetNpcEligibilityOverride|API-MMAPI-Dates-SetNpcEligibilityOverride]]; both gates normally need to pass before the game offers a date.

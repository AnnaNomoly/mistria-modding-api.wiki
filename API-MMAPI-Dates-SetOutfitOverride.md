# API: MMAPI::Dates::SetOutfitOverride

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Overrides the outfit an NPC uses for a date.

## Syntax

```cpp
void SetOutfitOverride(MMAPI::NPC::Ids npc, MMAPI::Dates::Ids date, const std::string& outfit);
```

## Notes

Requires [[MMAPI::Dates::Enable|API-MMAPI-Dates-Enable]]. The override persists until [[MMAPI::Dates::ClearOutfitOverride|API-MMAPI-Dates-ClearOutfitOverride]] is called.

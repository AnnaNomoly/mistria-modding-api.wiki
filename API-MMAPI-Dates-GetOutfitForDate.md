# API: MMAPI::Dates::GetOutfitForDate

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Returns the outfit an NPC will use for a date.

## Syntax

```cpp
std::string GetOutfitForDate(MMAPI::NPC::Ids npc, MMAPI::Dates::Ids date);
```

## Notes

Returns an empty string if the game uses the NPC's default outfit.

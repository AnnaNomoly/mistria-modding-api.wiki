# API: MMAPI::Schedule::GetCurrentDestination

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Returns the destination for an NPC's current scheduled action.

## Syntax

```cpp
YYTK::RValue GetCurrentDestination(MMAPI::NPC::Ids npc);
```

## Notes

Returns the raw GameMaker value because destination data can be structured. This is the schedule-level destination, not the lower-level routing target used by the activity handler.

# API: MMAPI::Schedule::GetCurrentAction

> [[API Reference|API-Reference]] / [[MMAPI::Schedule|API-MMAPI-Schedule]]

Returns the action for an NPC's current schedule step.

## Syntax

```cpp
YYTK::RValue GetCurrentAction(MMAPI::NPC::Ids npc);
```

## Notes

Returns the raw GameMaker value. This is the scheduled action intent; the actual activity assignment happens later through the NPC activity system.

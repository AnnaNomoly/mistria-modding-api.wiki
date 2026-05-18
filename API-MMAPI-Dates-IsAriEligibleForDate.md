# API: MMAPI::Dates::IsAriEligibleForDate

> [[API Reference|API-Reference]] / [[MMAPI::Dates|API-MMAPI-Dates]]

Returns whether Ari currently passes the per-NPC dating gate.

## Syntax

```cpp
bool IsAriEligibleForDate(MMAPI::NPC::Ids npc);
```

## Notes

Despite the game script name, this check takes an NPC id, not a date id. It covers broad player-side gates such as daily cooldowns and timing.

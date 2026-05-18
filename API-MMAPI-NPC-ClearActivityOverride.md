# API: MMAPI::NPC::ClearActivityOverride

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Clears an NPC activity override.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
void ClearActivityOverride(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC whose override should be removed.

## Usage

```cpp
MMAPI::NPC::ClearActivityOverride(MMAPI::NPC::Ids::Reina);
```

## Notes

After clearing the override, the game's normal routine system chooses the NPC's activities again.

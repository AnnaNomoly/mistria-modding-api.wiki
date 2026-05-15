# API: MMAPI::NPC::GetHeartLevel

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets an NPC's current heart level.

## Syntax

```cpp
int GetHeartLevel(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to read.

## Usage

```cpp
int level = MMAPI::NPC::GetHeartLevel(MMAPI::NPC::Ids::Adeline);
```

## Return Value

The heart level from `0` to `10`, or `0` if the NPC database entry cannot be resolved.

## Notes

This calls the game's own `heart_level@Npc@Npc` script, so it follows the game's current heart-point thresholds.

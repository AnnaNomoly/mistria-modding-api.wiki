# API: MMAPI::NPC::GetHeartPoints

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets an NPC's heart points.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
int GetHeartPoints(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to read.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
int hearts = MMAPI::NPC::GetHeartPoints(MMAPI::NPC::Ids::Celine);
```

## Return Value

Returns the NPC's heart points. Returns `0` if the NPC is not found.

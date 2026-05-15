# API: MMAPI::NPC::SetHeartPoints

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Sets an NPC's heart points.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
void SetHeartPoints(
    MMAPI::NPC::Ids npc,
    int value
);
```

## Parameters

#### npc

The NPC to modify.

#### value

The heart point value to assign.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
MMAPI::NPC::SetHeartPoints(MMAPI::NPC::Ids::Celine, 250);
```

## Return Value

This function does not return a value. If the NPC is not found, the function returns without changing heart points.

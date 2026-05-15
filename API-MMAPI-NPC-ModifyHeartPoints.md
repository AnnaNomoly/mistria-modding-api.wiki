# API: MMAPI::NPC::ModifyHeartPoints

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Adjusts an NPC's heart points.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
void ModifyHeartPoints(
    MMAPI::NPC::Ids npc,
    int amount
);
```

## Parameters

#### npc

The NPC to modify.

#### amount

The signed amount to add to the NPC's heart points.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
MMAPI::NPC::ModifyHeartPoints(MMAPI::NPC::Ids::Celine, 20);
```

## Return Value

This function does not return a value. If the NPC is not found, the function returns without changing heart points.

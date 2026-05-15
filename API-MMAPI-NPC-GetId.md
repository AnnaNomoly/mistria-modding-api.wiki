# API: MMAPI::NPC::GetId

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets the internal numeric ID for an NPC.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
int GetId(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to convert.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
int reina_id = MMAPI::NPC::GetId(MMAPI::NPC::Ids::Reina);
```

## Return Value

Returns the NPC's internal numeric ID.

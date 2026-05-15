# API: MMAPI::NPC::GetId

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets the internal numeric ID for an NPC.

## Syntax

```cpp
int GetId(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to convert.

## Usage

```cpp
int reina_id = MMAPI::NPC::GetId(MMAPI::NPC::Ids::Reina);
```

## Return Value

Returns the NPC's internal numeric ID.

# API: MMAPI::NPC::GetInternalName

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Gets an NPC's game-internal name.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
std::string GetInternalName(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to resolve.

## Usage

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
std::string name = MMAPI::NPC::GetInternalName(MMAPI::NPC::Ids::Adeline);
```

## Return Value

The internal name, or an empty string if the NPC ID is out of bounds.

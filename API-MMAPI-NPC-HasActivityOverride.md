# API: MMAPI::NPC::HasActivityOverride

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Returns whether an NPC currently has an activity override registered.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
bool HasActivityOverride(MMAPI::NPC::Ids npc);
```

## Parameters

#### npc

The NPC to check.

## Usage

```cpp
if (MMAPI::NPC::HasActivityOverride(MMAPI::NPC::Ids::Reina))
{
    MMAPI::Log::Info("Reina has an activity override.");
}
```

## Return Value

`true` if an override is registered for `npc`; otherwise `false`.

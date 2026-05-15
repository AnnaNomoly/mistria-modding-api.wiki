# API: MMAPI::NPC::TryFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::NPC|API-MMAPI-NPC]]

Resolves an NPC ID from its game-internal name.

## Syntax

> Enum: [[MMAPI::NPC::Ids|API-MMAPI-NPC-Ids]]

```cpp
std::optional<MMAPI::NPC::Ids> TryFromInternalName(const std::string& internal_name);
```

## Parameters

#### internal_name

The game-internal NPC name, such as `"adeline"` or `"balor"`.

## Usage

```cpp
auto npc = MMAPI::NPC::TryFromInternalName("adeline");
if (npc)
{
    int hearts = MMAPI::NPC::GetHeartPoints(*npc);
}
```

## Return Value

The matching `Ids` value, or `std::nullopt` if no NPC matches.

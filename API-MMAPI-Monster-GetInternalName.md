# API: MMAPI::Monster::GetInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Gets a monster's game-internal name.

## Syntax

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
std::string GetInternalName(MMAPI::Monster::Ids monster);
```

## Parameters

#### monster

The monster to resolve.

## Usage

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
std::string name = MMAPI::Monster::GetInternalName(MMAPI::Monster::Ids::Bat);
```

## Return Value

The internal name, or an empty string if the monster ID is out of bounds.

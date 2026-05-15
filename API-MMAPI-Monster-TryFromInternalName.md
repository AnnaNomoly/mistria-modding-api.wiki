# API: MMAPI::Monster::TryFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Resolves a monster ID from its game-internal name.

## Syntax

> Enum: [[MMAPI::Monster::Ids|API-MMAPI-Monster-Ids]]

```cpp
std::optional<MMAPI::Monster::Ids> TryFromInternalName(
    const std::string& internal_name
);
```

## Parameters

#### internal_name

The game-internal monster name, such as `"bat"` or `"bat_blue"`.

## Usage

```cpp
auto monster = MMAPI::Monster::TryFromInternalName("bat");
if (monster)
{
    MMAPI::Monster::SpawnMonster(320, 180, *monster);
}
```

## Return Value

The matching `Ids` value, or `std::nullopt` if no monster matches.

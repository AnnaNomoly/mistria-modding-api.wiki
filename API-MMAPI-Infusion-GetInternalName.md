# API: MMAPI::Infusion::GetInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Infusion|API-MMAPI-Infusion]]

Gets the game-internal string key for an infusion.

## Syntax

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
constexpr const char* GetInternalName(MMAPI::Infusion::Ids infusion);
```

## Parameters

#### infusion

The infusion ID to resolve.

## Usage

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
const char* key = MMAPI::Infusion::GetInternalName(MMAPI::Infusion::Ids::FireSword);
```

## Return Value

The internal game key, or `nullptr` if the value is unknown.

# API: MMAPI::Equipment::GetEquippedArmorInfusions

> [[API Reference|API-Reference]] / [[MMAPI::Equipment|API-MMAPI-Equipment]]

Counts infusions found on Ari's equipped armor.

## Syntax

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
std::map<MMAPI::Infusion::Ids, int> GetEquippedArmorInfusions();
```

## Usage

> Enum: [[MMAPI::Infusion::Ids|API-MMAPI-Infusion-Ids]]

```cpp
auto infusions = MMAPI::Equipment::GetEquippedArmorInfusions();
int speedy_count = infusions[MMAPI::Infusion::Ids::Speedy];
```

## Return Value

A map from infusion ID to count.

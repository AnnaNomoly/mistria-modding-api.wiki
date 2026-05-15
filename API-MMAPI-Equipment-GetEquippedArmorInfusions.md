# API: MMAPI::Equipment::GetEquippedArmorInfusions

> [[API Reference|API-Reference]] / [[MMAPI::Equipment|API-MMAPI-Equipment]]

Counts infusions found on Ari's equipped armor.

## Syntax

```cpp
std::map<MMAPI::Infusion::Ids, int> GetEquippedArmorInfusions();
```

## Usage

```cpp
auto infusions = MMAPI::Equipment::GetEquippedArmorInfusions();
int speedy_count = infusions[MMAPI::Infusion::Ids::Speedy];
```

## Return Value

A map from infusion ID to count.

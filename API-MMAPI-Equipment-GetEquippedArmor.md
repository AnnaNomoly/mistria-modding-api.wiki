# API: MMAPI::Equipment::GetEquippedArmor

> [[API Reference|API-Reference]] / [[MMAPI::Equipment|API-MMAPI-Equipment]]

Gets the live item structs currently equipped in Ari's armor slots.

## Syntax

```cpp
std::vector<YYTK::RValue> GetEquippedArmor();
```

## Usage

```cpp
for (YYTK::RValue armor : MMAPI::Equipment::GetEquippedArmor())
{
    MMAPI::Log::Info("Equipped armor slot found.");
}
```

## Return Value

A vector containing the equipped armor item structs.

# API: MMAPI::Equipment::GetEquippedArmorInternalNames

> [[API Reference|API-Reference]] / [[MMAPI::Equipment|API-MMAPI-Equipment]]

Gets the internal item names for Ari's equipped armor.

## Syntax

```cpp
std::vector<std::string> GetEquippedArmorInternalNames();
```

## Usage

```cpp
for (const std::string& name : MMAPI::Equipment::GetEquippedArmorInternalNames())
{
    MMAPI::Log::Info("Equipped armor: %s", name.c_str());
}
```

## Return Value

A vector of equipped armor recipe keys.

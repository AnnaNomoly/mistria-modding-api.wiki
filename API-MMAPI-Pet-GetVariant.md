# API: MMAPI::Pet::GetVariant

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Gets the pet's variant identifier.

## Syntax

```cpp
std::optional<std::string> GetVariant();
```

## Return Value

The variant string, such as `"dog_white"`, `"cat_calico"`, or `"sapling_blue"`, or `std::nullopt` if unavailable.

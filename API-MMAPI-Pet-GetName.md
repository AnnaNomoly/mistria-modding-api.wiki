# API: MMAPI::Pet::GetName

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Gets the pet's name.

## Syntax

```cpp
std::optional<std::string> GetName();
```

## Return Value

The pet's name, or `std::nullopt` if the pet is not acquired or the name cannot be read.

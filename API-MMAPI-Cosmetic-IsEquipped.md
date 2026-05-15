# API: MMAPI::Cosmetic::IsEquipped

> [[API Reference|API-Reference]] / [[MMAPI::Cosmetic|API-MMAPI-Cosmetic]]

Returns `true` if the named cosmetic is equipped in Ari's currently selected preset.

## Syntax

```cpp
bool IsEquipped(const std::string& cosmetic_name);
```

## Parameters

#### cosmetic_name

The internal cosmetic name to check.

## Usage

```cpp
if (MMAPI::Cosmetic::IsEquipped("hat_basic_blue"))
{
    // React to the cosmetic being equipped.
}
```

## Return Value

`true` if the named cosmetic is equipped in the active preset; otherwise `false`.

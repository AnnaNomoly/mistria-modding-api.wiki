# API: MMAPI::Cosmetic::IsUnlocked

> [[API Reference|API-Reference]] / [[MMAPI::Cosmetic|API-MMAPI-Cosmetic]]

Returns true if Ari has unlocked the given cosmetic.

## Syntax

```cpp
bool IsUnlocked(const std::string& cosmetic_name);
```

## Parameters

#### cosmetic_name

The internal cosmetic name to check.

## Usage

```cpp
if (!MMAPI::Cosmetic::IsUnlocked("head_flower_hat"))
{
    // Cosmetic reward is still available.
}
```

## Return Value

Returns `true` if Ari has unlocked the cosmetic; otherwise returns `false`.

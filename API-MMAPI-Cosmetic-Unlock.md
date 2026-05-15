# API: MMAPI::Cosmetic::Unlock

> [[API Reference|API-Reference]] / [[MMAPI::Cosmetic|API-MMAPI-Cosmetic]]

Unlocks the given cosmetic for Ari.

## Syntax

```cpp
bool Unlock(const std::string& cosmetic_name);
```

## Parameters

#### cosmetic_name

The internal cosmetic name to unlock.

## Usage

```cpp
if (MMAPI::Cosmetic::Unlock("head_flower_hat"))
{
    MMAPI::Game::CreateNotification(Self, Other, true, "mods/MyMod/cosmetic_unlocked");
}
```

## Return Value

Returns `true` if the cosmetic was newly unlocked. Returns `false` if it was already unlocked or if the cosmetic unlock data cannot be read.

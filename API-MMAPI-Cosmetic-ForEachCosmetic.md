# API: MMAPI::Cosmetic::ForEachCosmetic

> [[API Reference|API-Reference]] / [[MMAPI::Cosmetic|API-MMAPI-Cosmetic]]

Invokes a callback for every known cosmetic in the game's master cosmetic table.

## Syntax

```cpp
template <typename Fn>
void ForEachCosmetic(Fn fn);
```

## Parameters

#### fn

A callable invoked as `fn(cosmetic_name, cosmetic_data)` for each cosmetic.

## Usage

```cpp
MMAPI::Cosmetic::ForEachCosmetic([](const std::string& name, YYTK::RValue data)
{
    MMAPI::Log::Info("Cosmetic: %s", name.c_str());
});
```

## Notes

This reads `globalInstance.__pad.player_assets.inner`. `cosmetic_data` is the per-cosmetic struct.

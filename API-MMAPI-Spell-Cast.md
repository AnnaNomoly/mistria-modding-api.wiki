# API: MMAPI::Spell::Cast

Casts the given spell as Ari.

## Syntax

```cpp
void Cast(MMAPI::Spell::Ids spell);
```

## Parameters

`spell`
: The spell to cast. See [`MMAPI::Spell::Ids`](API-MMAPI-Spell-Ids.md).

## Usage

```cpp
MMAPI::Spell::Cast(MMAPI::Spell::Ids::FireBreath);
```

> [!IMPORTANT]
> Requires [`MMAPI::Spell::Enable`](API-MMAPI-Spell-Enable.md) to have been called.

## Return Value

This function does not return a value. If the required context is unavailable, it silently no-ops.

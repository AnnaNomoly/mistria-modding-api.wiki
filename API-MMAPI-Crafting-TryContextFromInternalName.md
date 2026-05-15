# API: MMAPI::Crafting::TryContextFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Resolves a crafting context from the game's internal recipe context name.

## Syntax

> Enum: [[MMAPI::Crafting::Context|API-MMAPI-Crafting-Context]]

```cpp
std::optional<MMAPI::Crafting::Context> TryContextFromInternalName(
    const std::string& internal_name
);
```

## Parameters

`internal_name`
: The game-internal context name, such as `"blacksmithing"` or `"cooking"`.

## Return Value

The matching `MMAPI::Crafting::Context`, or `std::nullopt` if no context matches that name.

## Usage

> Enum: [[MMAPI::Crafting::Context|API-MMAPI-Crafting-Context]]

```cpp
auto context = MMAPI::Crafting::TryContextFromInternalName("blacksmithing");
if (context == MMAPI::Crafting::Context::Blacksmithing)
{
    // Resolved from config or cross-mod data.
}
```

## Notes

This helper reads `globalInstance.__recipe_context__`, so call it after `MMAPI::Initialize`.

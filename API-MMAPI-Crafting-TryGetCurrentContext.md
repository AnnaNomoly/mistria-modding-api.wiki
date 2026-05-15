# API: MMAPI::Crafting::TryGetCurrentContext

> [[API Reference|API-Reference]] / [[MMAPI::Crafting|API-MMAPI-Crafting]]

Returns the active crafting menu context while a crafting menu is open.

## Syntax

> Enum: [[MMAPI::Crafting::Context|API-MMAPI-Crafting-Context]]

```cpp
std::optional<MMAPI::Crafting::Context> TryGetCurrentContext();
```

## Return Value

The active `MMAPI::Crafting::Context`, or `std::nullopt` if no crafting menu context is currently latched.

## Usage

> Enum: [[MMAPI::Crafting::Context|API-MMAPI-Crafting-Context]]

```cpp
auto context = MMAPI::Crafting::TryGetCurrentContext();
if (context == MMAPI::Crafting::Context::Cooking)
{
    // Only apply this behavior in the cooking menu.
}
```

## Notes

Requires `MMAPI::Crafting::Enable()`. MMAPI latches the context when the crafting menu initializes and clears it when the menu closes.

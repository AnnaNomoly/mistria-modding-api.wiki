# API: MMAPI::Game::SellShippingBinItems

> [[API Reference|API-Reference]] / [[MMAPI::Game|API-MMAPI-Game]]

Sells the current shipping bin contents.

## Syntax

```cpp
YYTK::RValue SellShippingBinItems();
```

## Usage

Call `SellShippingBinItems` when you want the game to process the shipping bin sale.

```cpp
YYTK::RValue result = MMAPI::Game::SellShippingBinItems();
if (result.m_Kind != YYTK::VALUE_UNDEFINED)
{
    YYTK::RValue gold_earned = result.GetMember("gold_earned");
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Game::Enable|API-MMAPI-Game-Enable]] to have been called.

## Return Value

Returns the sale result as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the required context is unavailable.

# API: MMAPI::Animal::ForEachXpValue

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Invokes a callable with every `MMAPI::Animal::XpValues` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachXpValue(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Animal::XpValues` argument.

## Usage

> Enum: [[MMAPI::Animal::XpValues|API-MMAPI-Animal-XpValues]]

```cpp
MMAPI::Animal::ForEachXpValue([](MMAPI::Animal::XpValues key)
{
    YYTK::RValue xp = MMAPI::Animal::GetXpValue(key);
    // ...
});
```

## Notes

`MMAPI::Animal::XpValueCount` is the total number of `XpValues` values and can be used directly when manual iteration is preferred.

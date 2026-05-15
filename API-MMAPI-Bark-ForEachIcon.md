# API: MMAPI::Bark::ForEachIcon

> [[API Reference|API-Reference]] / [[MMAPI::Bark|API-MMAPI-Bark]]

Invokes a callable with every `MMAPI::Bark::Icons` value, in ascending order.

## Syntax

```cpp
template <typename Fn>
void ForEachIcon(Fn fn);
```

## Parameters

`fn`
: A callable that accepts a single `MMAPI::Bark::Icons` argument.

## Usage

> Enum: [[MMAPI::Bark::Icons|API-MMAPI-Bark-Icons]]

```cpp
MMAPI::Bark::ForEachIcon([](MMAPI::Bark::Icons icon)
{
    // ...
});
```

## Notes

`MMAPI::Bark::IconCount` is the total number of `Icons` values and can be used directly when manual iteration is preferred.

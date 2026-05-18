# API: MMAPI::Pet::GetKind

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Gets the pet's kind.

## Syntax

```cpp
std::optional<MMAPI::Pet::Kinds> GetKind();
```

## Return Value

The pet kind, or `std::nullopt` if the pet is not acquired or the kind cannot be resolved.

## Notes

MMAPI delegates kind resolution to the game's `pet_kind@Pet@Pet` script rather than parsing the variant string directly.

# API: MMAPI::T2::HasWorldFact

> [[API Reference|API-Reference]] / [[MMAPI::T2|API-MMAPI-T2]]

Returns whether a world fact exists in the registry.

## Syntax

```cpp
bool HasWorldFact(const std::string& name);
```

## Usage

```cpp
if (MMAPI::T2::HasWorldFact("opened_void_seal"))
{
    YYTK::RValue value = MMAPI::T2::ReadWorldFact("opened_void_seal");
}
```

## Return Value

Returns `true` if the fact name is present in the world-fact registry; otherwise `false`.

## Notes

Requires [[MMAPI::T2::Enable|API-MMAPI-T2-Enable]].

This can distinguish a missing fact from a known fact whose value is currently undefined. That matters for mod content that may or may not be loaded in the current session.

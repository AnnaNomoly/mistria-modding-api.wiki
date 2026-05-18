# API: MMAPI::T2::ReadWorldFact

> [[API Reference|API-Reference]] / [[MMAPI::T2|API-MMAPI-T2]]

Reads a single world fact by name.

## Syntax

```cpp
YYTK::RValue ReadWorldFact(const std::string& name);
```

## Usage

```cpp
YYTK::RValue fact = MMAPI::T2::ReadWorldFact("opened_void_seal");
if (MMAPI::Engine::IsNumeric(fact) && fact.ToInt64() != 0)
{
    MMAPI::Log::Info("Void seal has been opened");
}
```

## Return Value

Returns the fact value as an `RValue`, or undefined if the context is unavailable, the fact is not in the registry, or the fact exists but has not been set.

## Notes

Requires [[MMAPI::T2::Enable|API-MMAPI-T2-Enable]].

This helper reads the full world-fact registry and then performs a member lookup. If you need many facts, prefer one [[MMAPI::T2::ReadAllWorldFacts|API-MMAPI-T2-ReadAllWorldFacts]] call and inspect the returned map yourself.

Use [[MMAPI::T2::HasWorldFact|API-MMAPI-T2-HasWorldFact]] when you need to distinguish "unknown fact" from "known fact with undefined value."

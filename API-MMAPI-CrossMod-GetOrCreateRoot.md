# API: MMAPI::CrossMod::GetOrCreateRoot

> [[API Reference|API-Reference]] / [[MMAPI::CrossMod|API-MMAPI-CrossMod]]

Gets the shared cross-mod root struct.

## Syntax

```cpp
YYTK::RValue GetOrCreateRoot();
```

## Usage

```cpp
YYTK::RValue root = MMAPI::CrossMod::GetOrCreateRoot();
if (root.m_Kind == YYTK::VALUE_OBJECT)
{
    // Shared cross-mod root is available.
}
```

## Return Value

Returns the global `__YYTK` struct as a `YYTK::RValue`. Returns an empty `YYTK::RValue` if the global instance is unavailable.

## Notes

The root struct is created on first use.

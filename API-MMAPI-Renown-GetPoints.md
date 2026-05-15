# API: MMAPI::Renown::GetPoints

> [[API Reference|API-Reference]] / [[MMAPI::Renown|API-MMAPI-Renown]]

Gets Ari's current renown points.

## Syntax

```cpp
YYTK::RValue GetPoints();
```

## Usage

```cpp
YYTK::RValue renown = MMAPI::Renown::GetPoints();
if (renown.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int points = static_cast<int>(renown.ToInt64());
}
```

## Return Value

Returns Ari's current renown points as a `YYTK::RValue`.

## Notes

Use this after MMAPI has been initialized and Ari's global data is available.

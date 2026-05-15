# API: MMAPI::Renown::GetCurrentLevel

> [[API Reference|API-Reference]] / [[MMAPI::Renown|API-MMAPI-Renown]]

Gets Ari's current renown level.

## Syntax

```cpp
YYTK::RValue GetCurrentLevel();
```

## Usage

```cpp
YYTK::RValue level = MMAPI::Renown::GetCurrentLevel();
if (level.m_Kind != YYTK::VALUE_UNDEFINED)
{
    int current_level = static_cast<int>(level.ToInt64());
}
```

## Return Value

Returns Ari's current renown level as a `YYTK::RValue`, or an undefined `YYTK::RValue` if the current renown level cannot be calculated.

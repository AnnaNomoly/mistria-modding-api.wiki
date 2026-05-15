# API: MMAPI::Renown::GetLevelCumulativeCost

> [[API Reference|API-Reference]] / [[MMAPI::Renown|API-MMAPI-Renown]]

Gets the cumulative renown points required to reach a level.

## Syntax

```cpp
YYTK::RValue GetLevelCumulativeCost(int level);
```

## Parameters

#### level

The renown level to evaluate.

## Usage

```cpp
YYTK::RValue cost = MMAPI::Renown::GetLevelCumulativeCost(10);
```

## Return Value

Returns the cumulative renown point cost as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` when `level` is less than one or a level cost cannot be read.

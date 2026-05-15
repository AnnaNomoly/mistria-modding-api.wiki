# API: MMAPI::Renown::GetLevelIndividualCost

> [[API Reference|API-Reference]] / [[MMAPI::Renown|API-MMAPI-Renown]]

Gets the renown points required for a single renown level.

## Syntax

```cpp
YYTK::RValue GetLevelIndividualCost(int level);
```

## Parameters

#### level

The renown level to evaluate.

## Usage

```cpp
YYTK::RValue cost = MMAPI::Renown::GetLevelIndividualCost(5);
```

## Return Value

Returns the individual renown point cost for the level as a `YYTK::RValue`.

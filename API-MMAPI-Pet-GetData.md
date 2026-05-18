# API: MMAPI::Pet::GetData

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Returns the pet singleton data struct.

## Syntax

```cpp
YYTK::RValue GetData();
```

## Return Value

Returns `globalInstance.__pet`, or an undefined `YYTK::RValue` if the pet data has not been populated.

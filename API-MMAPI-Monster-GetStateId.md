# API: MMAPI::Monster::GetStateId

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Gets the current FSM state ID from a monster instance.

## Syntax

```cpp
int GetStateId(YYTK::CInstance* monster);
```

## Parameters

#### monster

The live monster instance to inspect.

## Usage

```cpp
int state_id = MMAPI::Monster::GetStateId(monster);
```

## Return Value

The monster state ID, or `-1` if the instance is null or does not expose the expected state fields.

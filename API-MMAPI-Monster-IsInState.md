# API: MMAPI::Monster::IsInState

> [[API Reference|API-Reference]] / [[MMAPI::Monster|API-MMAPI-Monster]]

Returns whether a monster is currently in a specific state.

## Syntax

```cpp
template <typename StateEnum>
bool IsInState(YYTK::CInstance* monster, StateEnum state);
```

## Parameters

#### monster

The live monster instance to inspect.

#### state

One of the enums in `MMAPI::Monster::States`.

## Usage

> Enum: [[MMAPI::Monster::States::Bat|API-MMAPI-Monster-States-Bat]]

```cpp
if (MMAPI::Monster::IsInState(monster, MMAPI::Monster::States::Bat::Attack))
{
    MMAPI::Log::Info("Bat is attacking.");
}
```

## Return Value

`true` if the monster's current state ID matches `state`; otherwise `false`.

## Notes

The caller is responsible for pairing the monster with the correct category state enum.

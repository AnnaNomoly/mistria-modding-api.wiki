# API: MMAPI::Animal::RingBellOut

> [[API Reference|API-Reference]] / [[MMAPI::Animal|API-MMAPI-Animal]]

Rings a farm bell to send animals outside.

## Syntax

```cpp
void RingBellOut(
    YYTK::CInstance* farm_bell
);
```

## Parameters

#### farm_bell

The `obj_farm_bell` instance to ring.

## Usage

Call this from a callback where you have access to an `obj_farm_bell` instance.
```cpp
if (self &&
    self->m_Object &&
    strstr(self->m_Object->m_Name, "obj_farm_bell") &&
    !MMAPI::Game::IsPaused())
{
    MMAPI::Animal::RingBellOut(self);
}
```

## Return Value

This function does not return a value. It returns without ringing the bell if `farm_bell` is null or the instance does not expose `bell_out`.

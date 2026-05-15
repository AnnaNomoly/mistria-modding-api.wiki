# API: MMAPI::Tutorial::HasSeen

> [[API Reference|API-Reference]] / [[MMAPI::Tutorial|API-MMAPI-Tutorial]]

Returns whether Ari has already seen a tutorial.

## Syntax

> Enum: [[MMAPI::Tutorial::Ids|API-MMAPI-Tutorial-Ids]]

```cpp
bool HasSeen(MMAPI::Tutorial::Ids tutorial);
```

## Parameters

#### tutorial

The tutorial to check.

## Usage

> Enum: [[MMAPI::Tutorial::Ids|API-MMAPI-Tutorial-Ids]]

```cpp
if (!MMAPI::Tutorial::HasSeen(MMAPI::Tutorial::Ids::Fishing))
{
    MMAPI::Tutorial::Spawn(MMAPI::Tutorial::Ids::Fishing);
}
```

## Return Value

`true` if Ari has seen the tutorial; otherwise `false`.

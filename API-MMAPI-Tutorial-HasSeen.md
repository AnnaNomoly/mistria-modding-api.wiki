# API: MMAPI::Tutorial::HasSeen

Namespace: [[MMAPI::Tutorial|API-MMAPI-Tutorial]]

Returns whether Ari has already seen a tutorial.

## Syntax

```cpp
bool HasSeen(MMAPI::Tutorial::Ids tutorial);
```

## Parameters

#### tutorial

The tutorial to check.

## Usage

```cpp
if (!MMAPI::Tutorial::HasSeen(MMAPI::Tutorial::Ids::Fishing))
{
    MMAPI::Tutorial::Spawn(MMAPI::Tutorial::Ids::Fishing);
}
```

## Return Value

`true` if Ari has seen the tutorial; otherwise `false`.

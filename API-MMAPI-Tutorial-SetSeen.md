# API: MMAPI::Tutorial::SetSeen

> [[API Reference|API-Reference]] / [[MMAPI::Tutorial|API-MMAPI-Tutorial]]

Sets whether Ari has seen a tutorial.

## Syntax

> Enum: [[MMAPI::Tutorial::Ids|API-MMAPI-Tutorial-Ids]]

```cpp
void SetSeen(MMAPI::Tutorial::Ids tutorial, bool seen);
```

## Parameters

#### tutorial

The tutorial to update.

#### seen

`true` to mark the tutorial seen, or `false` to mark it unseen.

## Usage

> Enum: [[MMAPI::Tutorial::Ids|API-MMAPI-Tutorial-Ids]]

```cpp
MMAPI::Tutorial::SetSeen(MMAPI::Tutorial::Ids::Fishing, false);
```

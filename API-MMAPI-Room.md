# API: MMAPI::Room

Contains active-room object and instance iteration helpers.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it after `MMAPI::Initialize` when the function touches YYTK or game state.

## Pages

### Functions

- `MMAPI::Room::ForEachActiveInstance`
- `MMAPI::Room::ForEachObjectNode`
- `MMAPI::Room::ForEachObjectNodeWhere`
- `MMAPI::Room::FindObjectPositions`
- `MMAPI::Room::ContainsObject`


# API: MMAPI::Renown

Contains renown point and renown level helpers.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it after `MMAPI::Initialize` when the function touches YYTK or game state.

## Pages

### Functions

- `MMAPI::Renown::GetPoints`
- `MMAPI::Renown::GetLevelIndividualCost`
- `MMAPI::Renown::GetLevelCumulativeCost`
- `MMAPI::Renown::GetCurrentLevel`


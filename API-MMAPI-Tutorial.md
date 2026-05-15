# API: MMAPI::Tutorial

Contains tutorial identifiers and tutorial state helpers.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it after `MMAPI::Initialize` when the function touches YYTK or game state.

## Pages

### Types And Contexts

- [[MMAPI::Tutorial::Ids|API-MMAPI-Tutorial-Ids]]

### Functions

- [[MMAPI::Tutorial::ForEachId|API-MMAPI-Tutorial-ForEachId]]
- [[MMAPI::Tutorial::HasSeen|API-MMAPI-Tutorial-HasSeen]]
- [[MMAPI::Tutorial::SetSeen|API-MMAPI-Tutorial-SetSeen]]
- [[MMAPI::Tutorial::Spawn|API-MMAPI-Tutorial-Spawn]]


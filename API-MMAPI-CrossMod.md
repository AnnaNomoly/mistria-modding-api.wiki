# API: MMAPI::CrossMod

Contains helpers for shared cross-mod state on the global instance.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it after `MMAPI::Initialize` when the function touches YYTK or game state.

## Pages

### Functions

- [[MMAPI::CrossMod::GetOrCreateRoot|API-MMAPI-CrossMod-GetOrCreateRoot]]
- [[MMAPI::CrossMod::GetOrCreateMyStruct|API-MMAPI-CrossMod-GetOrCreateMyStruct]]
- [[MMAPI::CrossMod::TryGetModStruct|API-MMAPI-CrossMod-TryGetModStruct]]


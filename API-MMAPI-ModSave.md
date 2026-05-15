# API: MMAPI::ModSave

Contains helpers for per-save mod data files.

## Header

```cpp
#include <MMAPI/ModSave.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it after `MMAPI::Initialize` when the function touches YYTK or game state.

This header requires `nlohmann/json.hpp` and is intentionally not included by `<MMAPI/MMAPI.hpp>`.

## Pages

### Functions

- [[MMAPI::ModSave::GetPath|API-MMAPI-ModSave-GetPath]]
- [[MMAPI::ModSave::Read|API-MMAPI-ModSave-Read]]
- [[MMAPI::ModSave::Write|API-MMAPI-ModSave-Write]]
- [[MMAPI::ModSave::Delete|API-MMAPI-ModSave-Delete]]


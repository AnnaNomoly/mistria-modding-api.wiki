# API: MMAPI::Perk

Contains perk identifiers and active-perk checks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Perk::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Perk::Enable`](API-MMAPI-Perk-Enable.md)

### Types And Contexts

- [`MMAPI::Perk::Ids`](API-MMAPI-Perk-Ids.md)

### Functions

- [`MMAPI::Perk::ForEachId`](API-MMAPI-Perk-ForEachId.md)
- [`MMAPI::Perk::IsActive`](API-MMAPI-Perk-IsActive.md)


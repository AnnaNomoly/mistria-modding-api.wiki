# API: MMAPI::Anchor

Contains hooks for Anchor per-frame world ticks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Anchor::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Anchor::Enable`](API-MMAPI-Anchor-Enable.md)

### Hooks

- [`MMAPI::Anchor::Hooks::BeforeBeginStep`](API-MMAPI-Anchor-Hooks-BeforeBeginStep.md)


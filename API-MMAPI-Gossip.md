# API: MMAPI::Gossip

Contains hooks for gossip menu selections.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Gossip::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Gossip::Enable`](API-MMAPI-Gossip-Enable.md)

### Types And Contexts

- [`MMAPI::Gossip::AfterGetSelectionsContext`](API-MMAPI-Gossip-AfterGetSelectionsContext.md)

### Hooks

- [`MMAPI::Gossip::Hooks::AfterClose`](API-MMAPI-Gossip-Hooks-AfterClose.md)
- [`MMAPI::Gossip::Hooks::AfterGetSelections`](API-MMAPI-Gossip-Hooks-AfterGetSelections.md)


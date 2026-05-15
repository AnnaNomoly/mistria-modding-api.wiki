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

- [[MMAPI::Gossip::Enable|API-MMAPI-Gossip-Enable]]

### Types And Contexts

- [[MMAPI::Gossip::AfterGetSelectionsContext|API-MMAPI-Gossip-AfterGetSelectionsContext]]

### Hooks

- [[MMAPI::Gossip::Hooks::AfterClose|API-MMAPI-Gossip-Hooks-AfterClose]]
- [[MMAPI::Gossip::Hooks::AfterGetSelections|API-MMAPI-Gossip-Hooks-AfterGetSelections]]

### Functions

- [[MMAPI::Gossip::HasGossipedToday|API-MMAPI-Gossip-HasGossipedToday]]
- [[MMAPI::Gossip::SetHasGossipedToday|API-MMAPI-Gossip-SetHasGossipedToday]]


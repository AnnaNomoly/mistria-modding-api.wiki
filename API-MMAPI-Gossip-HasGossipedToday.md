# API: MMAPI::Gossip::HasGossipedToday

> [[API Reference|API-Reference]] / [[MMAPI::Gossip|API-MMAPI-Gossip]]

Returns whether Ari has already gossiped today.

## Syntax

```cpp
bool HasGossipedToday();
```

## Usage

```cpp
if (!MMAPI::Gossip::HasGossipedToday())
{
    MMAPI::Log::Info("Gossip is still available today.");
}
```

## Return Value

`true` if `__ari.has_gossiped_today` is set; otherwise `false`.

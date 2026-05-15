# API: MMAPI::Gossip::SetHasGossipedToday

> [[API Reference|API-Reference]] / [[MMAPI::Gossip|API-MMAPI-Gossip]]

Sets whether Ari has already gossiped today.

## Syntax

```cpp
void SetHasGossipedToday(bool value);
```

## Parameters

#### value

The new value for `__ari.has_gossiped_today`.

## Usage

```cpp
MMAPI::Gossip::SetHasGossipedToday(false);
```

## Notes

Set the value to `false` to allow the gossip menu to be used again today.

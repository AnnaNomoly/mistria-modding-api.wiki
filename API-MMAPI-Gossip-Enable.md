# API: MMAPI::Gossip::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Gossip|API-MMAPI-Gossip]]

Activates Gossip utility functions. Eagerly installs the `get_gossip_selections` and `on_close@GossipMenu@GossipMenu` script hooks used by `Hooks::AfterGetSelections` and `Hooks::AfterClose`.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Gossip::Enable();
```

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.

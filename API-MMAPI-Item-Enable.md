# API: MMAPI::Item::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Enables the Item namespace and installs the Item hook group.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from `ModuleInitialize`, after `MMAPI::Initialize`, if your mod needs Item utility functions or early Item state.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");

MMAPI::Status status = MMAPI::Item::Enable();
if (!MMAPI::IsSuccess(status))
{
    MMAPI::Log::Error("Item::Enable failed: %s", MMAPI::ToString(status));
    return AURIE_MODULE_INTERNAL_ERROR;
}
```

Registering an `MMAPI::Item::Hooks::*` callback also enables the Item namespace automatically. Calling `Enable()` directly is useful when you need Item helpers but do not register an Item hook yourself.

## Installed Hooks

`Item::Enable()` installs the Item hook group used by:

| Hook | Purpose |
| ---- | ------- |
| [[BeforeUseItem|API-MMAPI-Item-Hooks-BeforeUseItem]] | Observe or cancel item usage. |
| [[BeforeDropItem|API-MMAPI-Item-Hooks-BeforeDropItem]] | Observe or cancel item drops. |
| [[BeforeGiveItem|API-MMAPI-Item-Hooks-BeforeGiveItem]] | Observe or modify items being given. |
| [[AfterGetUiIcon|API-MMAPI-Item-Hooks-AfterGetUiIcon]] | Replace item UI icons. |
| [[AfterGetDisplayName|API-MMAPI-Item-Hooks-AfterGetDisplayName]] | Replace item display names. |
| [[AfterGetDisplayDescription|API-MMAPI-Item-Hooks-AfterGetDisplayDescription]] | Replace item display descriptions. |
| [[AfterCreateItemPrototypes|API-MMAPI-Item-Hooks-AfterCreateItemPrototypes]] | Read the item prototype array after the game creates it. |
| [[BeforeGetTreasure|API-MMAPI-Item-Hooks-BeforeGetTreasure]] | Observe treasure source information before treasure is rolled. |

## Dependencies

`Item::Enable()` also enables:

| Namespace | Why |
| --------- | --- |
| [[MMAPI::Instance|API-MMAPI-Instance-Enable]] | Required for Ari context used by Item helpers such as `Drop`. |
| [[MMAPI::Text|API-MMAPI-Text-Enable]] | Required for localized item names. |

## Return Value

Returns `MMAPI::Status::Success` if the namespace is enabled or was already enabled. Otherwise returns the first failing dependency or hook-install status.

## Notes

`create_item_prototypes` fires early during game startup. If your mod needs item prototypes, call `Item::Enable()` immediately after `MMAPI::Initialize`.

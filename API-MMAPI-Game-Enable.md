# API: MMAPI::Game::Enable

Activates Game utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [`SellShippingBinItems`](API-MMAPI-Game-SellShippingBinItems.md) and [`StopSceneAudio`](API-MMAPI-Game-StopSceneAudio.md). Cascades to [`MMAPI::Instance::Enable`](API-MMAPI-Instance-Enable.md) and [`MMAPI::Weather::Enable`](API-MMAPI-Weather-Enable.md). Registering any `MMAPI::Game::Hooks::*` callback enables automatically for you.

Most other Game utilities (`IsPaused`, `WindowHasFocus`, `GetCurrentRoomName`, `GetXpValue`, `CreateNotification`, etc.) read state directly and do not require `Enable()`.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Game::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.

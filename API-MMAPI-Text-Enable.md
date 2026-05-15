# API: MMAPI::Text::Enable

> [[API Reference|API-Reference]] / [[MMAPI::Text|API-MMAPI-Text]]

Activates Text utility functions that directly call game scripts.

## Syntax

```cpp
MMAPI::Status Enable();
```

## Usage

Call once from your `ModuleInitialize`, after `MMAPI::Initialize`. Required to use [[GetLocalizedString|API-MMAPI-Text-GetLocalizedString]], [[PlayConversation|API-MMAPI-Text-PlayConversation]], and [[CloseTextbox|API-MMAPI-Text-CloseTextbox]]. Registering any `MMAPI::Text::Hooks::*` callback enables automatically for you.

```cpp
MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
MMAPI::Text::Enable();
```

## Return Value

`MMAPI::Status::Success` if the hooks are installed (or already were); otherwise an MMAPI error status.

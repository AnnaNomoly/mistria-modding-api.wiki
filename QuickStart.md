# Quick Start

Include MMAPI from your mod and initialize it once from `ModuleInitialize`.

```cpp
#include <MMAPI/MMAPI.hpp>

static YYTK::YYTKInterface* g_ModuleInterface = nullptr;

static bool RequireMMAPI(MMAPI::Status status, const char* label)
{
    if (MMAPI::IsSuccess(status))
        return true;

    MMAPI::Log::Error("%s failed: %s", label, MMAPI::ToString(status));
    return false;
}

EXPORTED Aurie::AurieStatus ModuleInitialize(
    IN Aurie::AurieModule* Module,
    IN const std::filesystem::path& ModulePath
)
{
    Aurie::AurieStatus status = Aurie::ObGetInterface(
        "YYTK_Main",
        reinterpret_cast<Aurie::AurieInterfaceBase*&>(g_ModuleInterface)
    );

    if (!Aurie::AurieSuccess(status))
        return AURIE_MODULE_DEPENDENCY_NOT_RESOLVED;

    YYTK::CInstance* global_instance = nullptr;
    g_ModuleInterface->GetGlobalInstance(&global_instance);

    MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);
    MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);

    MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");

    if (!RequireMMAPI(MMAPI::Player::Enable(), "Player::Enable"))
        return AURIE_MODULE_INTERNAL_ERROR;

    if (!RequireMMAPI(MMAPI::Player::Hooks::BeforeStaminaChange(OnStaminaChange), "BeforeStaminaChange"))
        return AURIE_MODULE_INTERNAL_ERROR;

    return AURIE_SUCCESS;
}
```

## Next Steps

- Read [`MMAPI::Initialize`](API-MMAPI-Initialize.md) for startup requirements.
- Read [`MMAPI::Log`](API-MMAPI-Log.md) for log sinks and levels.
- Browse the [API Reference](API-Reference.md) when you need a specific namespace, helper, hook, or context type.

# API: MMAPI::Initialize

Initializes MMAPI for the current mod. Call once from `ModuleInitialize` before using any other MMAPI API.

## Syntax

```cpp
void Initialize(
    YYTK::YYTKInterface* module_interface,
    YYTK::CInstance*     global,
    Aurie::AurieModule*  module,
    const char*          mod_name,
    const char*          mod_version
);
```

## Parameters

`module_interface`
: The `YYTKInterface` pointer resolved from `YYTK_Main`.

`global`
: The GML global instance pointer obtained from `YYTKInterface::GetGlobalInstance`.

`module`
: The Aurie module pointer passed to `ModuleInitialize`. MMAPI needs this when installing hooks through Aurie.

`mod_name`
: The mod name used in MMAPI log output and per-mod log paths.

`mod_version`
: The mod version used in MMAPI log output.

## Usage

> Enums: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]], [[MMAPI::Log::Level|API-MMAPI-Log-Level]]

```cpp
static YYTK::YYTKInterface* g_ModuleInterface = nullptr;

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

    // Set MMAPI logger settings.
    MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);
    MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);

    // Initialize MMAPI.
    MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");

    // Register early hooks immediately after Initialize.
    MMAPI::Item::Enable();

    return AURIE_SUCCESS;
}
```

## Notes

`Initialize` stores pointers; it does not install hooks by itself. Hook installation happens through module `Enable()` calls and `Hooks::*` registrars.

`Initialize` writes the MMAPI startup banner as the first MMAPI log line. The banner always reaches the console. It reaches the file log only if `MMAPI::Log::Sinks::File` was enabled before `Initialize`.

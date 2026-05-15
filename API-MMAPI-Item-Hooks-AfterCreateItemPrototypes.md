# API: MMAPI::Item::Hooks::AfterCreateItemPrototypes

> [[API Reference|API-Reference]] / [[MMAPI::Item|API-MMAPI-Item]]

Registers a callback that runs after the game's `create_item_prototypes` script.

The script builds the full item prototype array indexed by `item_id`. This hook is the safest place to read that array during startup.

## Syntax

```cpp
MMAPI::Status AfterCreateItemPrototypes(
    void(*callback)(MMAPI::Item::CreateItemPrototypesContext&)
);
```

## Parameters

`callback`
: A function called with [[MMAPI::Item::CreateItemPrototypesContext|API-MMAPI-Item-CreateItemPrototypesContext]].

## Context

| Function | Usage |
| -------- | ----- |
| `ctx.GetItemPrototypes()` | Returns the prototype array as a `YYTK::RValue`. |
| `ctx.Count()` | Returns the number of entries in the prototype array. |

Use `YYTKInterface::GetArrayEntry` to read individual prototype entries.

## Usage

```cpp
static YYTK::YYTKInterface* g_ModuleInterface = nullptr;
static std::map<int, YYTK::RValue> item_id_to_prototype;

void HandleCreateItemPrototypes(MMAPI::Item::CreateItemPrototypesContext& ctx)
{
    YYTK::RValue prototypes = ctx.GetItemPrototypes();

    for (size_t i = 0; i < ctx.Count(); i++)
    {
        YYTK::RValue* entry = nullptr;
        g_ModuleInterface->GetArrayEntry(prototypes, i, entry);

        if (entry)
            item_id_to_prototype[static_cast<int>(i)] = *entry;
    }
}

MMAPI::Item::Hooks::AfterCreateItemPrototypes(HandleCreateItemPrototypes);
```

## Return Value

Returns `MMAPI::Status::Success` if the callback was registered.

Returns `MMAPI::Status::AlreadyRegistered` if a callback is already registered for this hook.

Otherwise returns the first failing status from `MMAPI::Item::Enable()`.

## Notes

This hook fires early during startup and only when the game creates item prototypes. Register it immediately after `MMAPI::Initialize` if your mod depends on it.

The context is for reading the prototype array at the time the game creates it. Avoid treating late registration as a replay of startup state.

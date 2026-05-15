# MMAPI API Documentation

MMAPI is an unofficial, header-only C++ modding API for [Fields of Mistria](https://www.fieldsofmistria.com/) mods built with [YYToolkit](https://github.com/AurieFramework/YYToolkit) and [Aurie](https://github.com/AurieFramework/Aurie).

It abstracts common Fields of Mistria systems behind typed C++ helpers and hooks, including player state, items, inventory, locations, weather, dungeons, status effects, UI, text, input, and more.

MMAPI is designed to be included directly by each mod at build time. It does not load as its own DLL. At runtime, MMAPI uses the mod's YYTK and Aurie module pointers to call game scripts, install hooks, and expose game behavior through public C++ APIs.

## Quick Access

- [Quick Start](QuickStart.md)
- [API Reference](API-Reference.md)
- [MMAPI::Initialize](API-MMAPI-Initialize.md)
- [MMAPI::Log](API-MMAPI-Log.md)
- [MMAPI::Status](API-MMAPI-Status.md)

## Core Concepts

### MMAPI Initialize

Call `MMAPI::Initialize` once from `ModuleInitialize`, after resolving the YYTK interface and global instance. Every MMAPI function assumes this has already happened.

If `Initialize` receives a null YYTK interface, global instance, or Aurie module pointer, later MMAPI calls will fail with `MMAPI::Status::NotInitialized` or log a warning.

### Logging

MMAPI logs to the console by default. To capture MMAPI startup and setup logs in your mod's file log, configure logging before `MMAPI::Initialize`.

```cpp
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);
MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);

MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
```

The startup banner always reaches the console. It reaches the file log only when the file sink is already enabled before `Initialize`.

### Module Enable

Most MMAPI namespaces have an `Enable()` function.

`Enable()` activates the namespace and installs the game hooks MMAPI needs for that namespace to work. It also enables any MMAPI namespaces it depends on.

For example, `MMAPI::Item::Enable()` enables the Item namespace, cascades to `Instance` and `Text`, and installs the Item hook group used by `MMAPI::Item::Hooks::*`.

`Enable()` is idempotent. Calling it more than once is safe.

### Hooks

Hooks live under a namespace's `Hooks` namespace.

```cpp
MMAPI::Game::Hooks::AfterLoadGame(OnLoadGame);
MMAPI::Item::Hooks::BeforeUseItem(OnUseItem);
MMAPI::Player::Hooks::BeforeHealthChange(OnHealthChange);
```

Registering a hook also enables the namespace automatically. Explicit `Enable()` calls are only needed when you want utility functions without registering a hook.

Each public MMAPI hook stores one callback for the current mod process. Registering a second callback for the same hook returns `MMAPI::Status::AlreadyRegistered`.

### Status Values

Public MMAPI setup APIs return `MMAPI::Status`.

| Value | Meaning |
| ----- | ------- |
| `MMAPI::Status::Success` | The operation completed successfully. |
| `MMAPI::Status::InvalidParameter` | A required argument was null or invalid. |
| `MMAPI::Status::NotInitialized` | `MMAPI::Initialize` has not been called correctly. |
| `MMAPI::Status::AlreadyRegistered` | A callback is already registered for that hook. |
| `MMAPI::Status::InstallFailed` | MMAPI could not install the underlying YYTK/Aurie hook. |

Use `MMAPI::IsSuccess(status)` for checks and `MMAPI::ToString(status)` for logging.

### Hook Timing

MMAPI hook names describe when the callback runs.

| Prefix | Meaning |
| ------ | ------- |
| `Before` | Runs before the game script. Context hooks may allow argument changes or cancellation. |
| `After` | Runs after the game script. Context hooks may expose the result or allow result replacement. |
| `On` | Observes an event-like flow that is not a simple before/after script wrapper. |

MMAPI still sits on top of YYTK. Cross-mod ordering, cancellation side effects, and load timing follow YYTK and Aurie behavior.

### Early Startup Hooks

Some game scripts fire very early during startup. If a mod needs those hooks, register them immediately after `MMAPI::Initialize`, before config loading or other slow work.

`MMAPI::Item::Enable()` is a common example because it installs the `create_item_prototypes` hook used to cache item prototypes.

### Latched Context

Some utility functions need a live game object context even though the public API does not ask you to pass `Self` or `Other`.

MMAPI captures those contexts from hooks and object callbacks. These captured pointers are cleared when the game returns to the title screen so stale game instances are not reused across saves.

If a utility function depends on a latched context, its API page calls that out.

## Notes

The docs are written for MMAPI's public header-only API. Helpers not listed here are implementation details and may change without notice.

When in doubt, prefer the public namespace helper over calling YYTK directly. Use YYTK directly only when MMAPI does not expose the game behavior you need.

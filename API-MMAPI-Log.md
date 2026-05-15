# API: MMAPI::Log

Contains MMAPI logging helpers and log sink controls.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

This namespace does not expose `Enable()`. Use it directly after including the header.

Log configuration functions can be called before `MMAPI::Initialize`. Do that when you want the startup banner and early setup logs to be captured in the file log.

> Enums: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]], [[MMAPI::Log::Level|API-MMAPI-Log-Level]]

```cpp
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);
MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);

MMAPI::Initialize(g_ModuleInterface, global_instance, Module, "MyMod", "1.0.0");
```

The default level is `Info`, and the default sink is `Console`. The startup banner always reaches the console. It reaches the file log only when `File` is enabled before `Initialize`.

## Levels And Sinks

MMAPI log levels are ordered from most verbose to least verbose:

| Level | Usage |
| ----- | ----- |
| `MMAPI::Log::Level::Trace` | High-volume diagnostics such as dependency edges and individual script-hook installs. Trace messages are file-only. |
| `MMAPI::Log::Level::Debug` | Module activation, public hook registration, and other setup details useful while developing a mod. |
| `MMAPI::Log::Level::Info` | Normal informational messages. |
| `MMAPI::Log::Level::Warn` | Recoverable problems or unusual state. |
| `MMAPI::Log::Level::Error` | Errors that prevent expected behavior. |

`Debug`, `Info`, `Warn`, and `Error` use the active sink bitmask from [[SetSinks|API-MMAPI-Log-SetSinks]].

`Trace` is always file-only. Trace messages are never written to the console, even when `MMAPI::Log::Sinks::Console` is enabled. If Trace logging is active but the file sink is disabled, MMAPI reports that once to the console and drops Trace messages.

## Message Formatting

The message functions use printf-style formatting.

```cpp
MMAPI::Log::Info("Loaded %d config entries", entry_count);
MMAPI::Log::Warn("Unknown item id: %d", item_id);
```

Console output includes the mod name, mod version, and level. File output includes a timestamp and level.

## Pages

### Types

- [[MMAPI::Log::Level|API-MMAPI-Log-Level]]
- [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

### Configuration

- [[MMAPI::Log::SetLevel|API-MMAPI-Log-SetLevel]]
- [[MMAPI::Log::GetLevel|API-MMAPI-Log-GetLevel]]
- [[MMAPI::Log::SetSinks|API-MMAPI-Log-SetSinks]]
- [[MMAPI::Log::GetSinks|API-MMAPI-Log-GetSinks]]
- [[MMAPI::Log::SetFilePath|API-MMAPI-Log-SetFilePath]]
- [[MMAPI::Log::GetFilePath|API-MMAPI-Log-GetFilePath]]

### Messages

- [[MMAPI::Log::Trace|API-MMAPI-Log-Trace]]
- [[MMAPI::Log::Debug|API-MMAPI-Log-Debug]]
- [[MMAPI::Log::DebugFile|API-MMAPI-Log-DebugFile]]
- [[MMAPI::Log::Info|API-MMAPI-Log-Info]]
- [[MMAPI::Log::Warn|API-MMAPI-Log-Warn]]
- [[MMAPI::Log::Error|API-MMAPI-Log-Error]]

### Diagnostics

- [[MMAPI::Log::DumpDependencyGraphTree|API-MMAPI-Log-DumpDependencyGraphTree]]
- [[MMAPI::Log::DumpDependencyGraphFlat|API-MMAPI-Log-DumpDependencyGraphFlat]]

## Notes

File-sink log failures are reported to the console once per session.

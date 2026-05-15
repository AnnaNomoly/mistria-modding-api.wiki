# API: MMAPI::Log::Level

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Log severity used by [[SetLevel|API-MMAPI-Log-SetLevel]] and the message functions.

## Syntax

```cpp
enum class Level : int
{
    Trace = 0,
    Debug = 1,
    Info  = 2,
    Warn  = 3,
    Error = 4,
};
```

## Values

| Value | Usage |
| ----- | ----- |
| `MMAPI::Log::Level::Trace` | High-volume diagnostics. Trace messages are file-only. |
| `MMAPI::Log::Level::Debug` | Setup details useful while developing a mod. |
| `MMAPI::Log::Level::Info` | Normal informational messages. |
| `MMAPI::Log::Level::Warn` | Recoverable problems or unusual state. |
| `MMAPI::Log::Level::Error` | Errors that prevent expected behavior. |

## Usage

> Enum: [[MMAPI::Log::Level|API-MMAPI-Log-Level]]

```cpp
MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);
```

## Notes

The default level is `MMAPI::Log::Level::Info`.

Setting a level allows that level and all less-verbose levels. For example, `Debug` allows `Debug`, `Info`, `Warn`, and `Error`, but drops `Trace`.

# API: MMAPI::Log::Sinks

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Bitmask of active log destinations.

## Syntax

```cpp
enum class Sinks : int
{
    None    = 0,
    Console = 1 << 0,
    File    = 1 << 1,
};

constexpr Sinks operator|(Sinks a, Sinks b) noexcept;
constexpr Sinks operator&(Sinks a, Sinks b) noexcept;
constexpr bool HasSink(Sinks all, Sinks one) noexcept;
```

## Values

| Value | Usage |
| ----- | ----- |
| `MMAPI::Log::Sinks::None` | Disables normal log output. |
| `MMAPI::Log::Sinks::Console` | Writes to the YYTK console. |
| `MMAPI::Log::Sinks::File` | Writes to the MMAPI file log. |

## Usage

> Enum: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);

if (MMAPI::Log::HasSink(MMAPI::Log::GetSinks(), MMAPI::Log::Sinks::File))
{
    MMAPI::Log::Debug("File logging is enabled");
}
```

## Notes

The default sink is `MMAPI::Log::Sinks::Console`.

Trace messages are always file-only and still require `MMAPI::Log::Sinks::File`.

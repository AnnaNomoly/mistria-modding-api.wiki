# API: MMAPI::Log::Trace

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes a Trace-level message.

## Syntax

```cpp
template <typename... Args>
void Trace(const char* format, Args... args);
```

## Parameters

`format`
: The printf-style format string.

`args`
: Values used by the format string.

## Usage

> Enums: [[MMAPI::Log::Level|API-MMAPI-Log-Level]], [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::SetLevel(MMAPI::Log::Level::Trace);
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);

MMAPI::Log::Trace("Installing hook group: %s", hook_group_name);
```

## Return Value

This function does not return a value.

## Notes

Trace messages are file-only. They never write to the console and require the file sink to be enabled.

Use Trace for high-volume diagnostics that should stay out of the console.

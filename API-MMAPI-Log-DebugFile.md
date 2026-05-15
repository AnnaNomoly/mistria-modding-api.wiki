# API: MMAPI::Log::DebugFile

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes a Debug-level message to the file log only.

## Syntax

```cpp
template <typename... Args>
void DebugFile(const char* format, Args... args);
```

## Parameters

`format`
: The printf-style format string.

`args`
: Values used by the format string.

## Usage

> Enums: [[MMAPI::Log::Level|API-MMAPI-Log-Level]], [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);

int entry_count = 12;
MMAPI::Log::DebugFile("Loaded %d config entries", entry_count);
```

## Return Value

This function does not return a value.

## Notes

`DebugFile` respects the current log level and only writes when the file sink is enabled. It never writes to the console.

Use [[MMAPI::Log::Trace|API-MMAPI-Log-Trace]] for high-volume diagnostics that should follow MMAPI's Trace sink policy.

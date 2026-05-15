# API: MMAPI::Log::SetSinks

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Sets the active log destinations.

## Syntax

> Enum: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
void SetSinks(MMAPI::Log::Sinks sinks) noexcept;
```

## Parameters

`sinks`
: The sink bitmask to use for future log messages.

## Usage

> Enum: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::SetSinks(MMAPI::Log::Sinks::Console | MMAPI::Log::Sinks::File);
```

## Return Value

This function does not return a value.

## Notes

The default sink is [[MMAPI::Log::Sinks::Console|API-MMAPI-Log-Sinks]].

Call this before [[MMAPI::Initialize|API-MMAPI-Initialize]] if you want the startup banner to be written to the file log.

`MMAPI::Log::Trace` is always file-only. It never writes to the console, even when the console sink is enabled.

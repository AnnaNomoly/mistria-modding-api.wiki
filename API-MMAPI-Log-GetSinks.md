# API: MMAPI::Log::GetSinks

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Returns the current log sink bitmask.

## Syntax

> Enum: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
MMAPI::Log::Sinks GetSinks() noexcept;
```

## Usage

> Enum: [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]]

```cpp
if (MMAPI::Log::HasSink(MMAPI::Log::GetSinks(), MMAPI::Log::Sinks::File))
{
    MMAPI::Log::Debug("File sink is enabled");
}
```

## Return Value

Returns the current [[MMAPI::Log::Sinks|API-MMAPI-Log-Sinks]] bitmask.

## Notes

Use `MMAPI::Log::HasSink` when checking for a specific sink.

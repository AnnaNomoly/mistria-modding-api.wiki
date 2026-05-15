# API: MMAPI::Log::SetLevel

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Sets the minimum log level.

## Syntax

> Enum: [[MMAPI::Log::Level|API-MMAPI-Log-Level]]

```cpp
void SetLevel(MMAPI::Log::Level level) noexcept;
```

## Parameters

`level`
: The lowest severity that should be written.

## Usage

> Enum: [[MMAPI::Log::Level|API-MMAPI-Log-Level]]

```cpp
MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);
```

## Return Value

This function does not return a value.

## Notes

The default level is [[MMAPI::Log::Level::Info|API-MMAPI-Log-Level]].

Call this before [[MMAPI::Initialize|API-MMAPI-Initialize]] if you want MMAPI startup logs to use the new level.

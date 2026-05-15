# API: MMAPI::Log::Info

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes an Info-level message.

## Syntax

```cpp
template <typename... Args>
void Info(const char* format, Args... args);
```

## Parameters

`format`
: The printf-style format string.

`args`
: Values used by the format string.

## Usage

```cpp
MMAPI::Log::Info("Loaded config file: %s", config_path.string().c_str());
```

## Return Value

This function does not return a value.

## Notes

Info messages are enabled by default.

Info messages use the active sink bitmask from [[SetSinks|API-MMAPI-Log-SetSinks]].

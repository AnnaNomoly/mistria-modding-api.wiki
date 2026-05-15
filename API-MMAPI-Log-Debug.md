# API: MMAPI::Log::Debug

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes a Debug-level message.

## Syntax

```cpp
template <typename... Args>
void Debug(const char* format, Args... args);
```

## Parameters

`format`
: The printf-style format string.

`args`
: Values used by the format string.

## Usage

> Enum: [[MMAPI::Log::Level|API-MMAPI-Log-Level]]

```cpp
MMAPI::Log::SetLevel(MMAPI::Log::Level::Debug);
MMAPI::Log::Debug("Loaded %d config entries", entry_count);
```

## Return Value

This function does not return a value.

## Notes

Debug messages are dropped when the active level is `Info`, `Warn`, or `Error`.

Debug messages use the active sink bitmask from [[SetSinks|API-MMAPI-Log-SetSinks]].

# API: MMAPI::Log::Warn

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes a Warn-level message.

## Syntax

```cpp
template <typename... Args>
void Warn(const char* format, Args... args);
```

## Parameters

`format`
: The printf-style format string.

`args`
: Values used by the format string.

## Usage

```cpp
MMAPI::Log::Warn("Unknown item id: %d", item_id);
```

## Return Value

This function does not return a value.

## Notes

Use Warn for recoverable problems or unusual state that should be visible during normal troubleshooting.

Warn messages use the active sink bitmask from [[SetSinks|API-MMAPI-Log-SetSinks]].

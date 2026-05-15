# API: MMAPI::Log::Error

> [[API Reference|API-Reference]] / [[MMAPI::Log|API-MMAPI-Log]]

Writes an Error-level message.

## Syntax

```cpp
template <typename... Args>
void Error(const char* format, Args... args);
```

## Parameters

`format`
: The printf-style format string.

`args`
: Values used by the format string.

## Usage

```cpp
MMAPI::Status status = MMAPI::Player::Enable();
if (!MMAPI::IsSuccess(status))
{
    MMAPI::Log::Error("Player::Enable failed: %s", MMAPI::ToString(status));
}
```

## Return Value

This function does not return a value.

## Notes

Use Error for failures that prevent expected behavior.

Error messages use the active sink bitmask from [[SetSinks|API-MMAPI-Log-SetSinks]].

# API: MMAPI::Log::GetLevel

Returns the current minimum log level.

## Syntax

```cpp
MMAPI::Log::Level GetLevel() noexcept;
```

## Usage

```cpp
if (MMAPI::Log::GetLevel() == MMAPI::Log::Level::Trace)
{
    MMAPI::Log::Trace("Trace logging is active");
}
```

## Return Value

Returns the current [`MMAPI::Log::Level`](API-MMAPI-Log-Level.md).

## Notes

This function only reports the configured level. It does not check whether any sink is enabled.

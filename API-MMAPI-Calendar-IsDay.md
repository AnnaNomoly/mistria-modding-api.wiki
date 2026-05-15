# API: MMAPI::Calendar::IsDay

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Returns whether the current game time is day.

## Syntax

```cpp
bool IsDay();
```

## Usage

```cpp
if (MMAPI::Calendar::IsDay())
{
    MMAPI::Log::Info("Daytime behavior is active.");
}
```

## Return Value

`true` if the current game clock time is before the night start time; otherwise `false`.

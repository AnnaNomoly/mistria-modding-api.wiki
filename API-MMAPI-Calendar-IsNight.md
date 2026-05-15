# API: MMAPI::Calendar::IsNight

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Returns whether the current game time is night.

## Syntax

```cpp
bool IsNight();
```

## Usage

```cpp
if (MMAPI::Calendar::IsNight())
{
    MMAPI::Log::Info("Nighttime behavior is active.");
}
```

## Notes

Night starts at `MMAPI::Calendar::NightStartTimeInSeconds`, currently 8 PM.

## Return Value

`true` if the current game clock time is at or after the night start time; otherwise `false`.

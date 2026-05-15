# API: MMAPI::Calendar::IsInTimeRange

> [[API Reference|API-Reference]] / [[MMAPI::Calendar|API-MMAPI-Calendar]]

Returns whether the current game time is within a range.

## Syntax

```cpp
bool IsInTimeRange(int start_seconds, int end_seconds);
```

## Parameters

#### start_seconds

Inclusive start of the range, in game-clock seconds.

#### end_seconds

Exclusive end of the range, in game-clock seconds.

## Usage

```cpp
if (MMAPI::Calendar::IsInTimeRange(28800, 64800))
{
    MMAPI::Log::Info("The current time is between 08:00 and 18:00.");
}
```

## Notes

The game's clock is monotonic within a day cycle and does not wrap at midnight. To express an overnight range, use an `end_seconds` value past `86400`.

## Return Value

`true` if the current game time is greater than or equal to `start_seconds` and less than `end_seconds`; otherwise `false`.

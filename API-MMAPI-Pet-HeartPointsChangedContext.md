# API: MMAPI::Pet::HeartPointsChangedContext

> [[API Reference|API-Reference]] / [[MMAPI::Pet|API-MMAPI-Pet]]

Context passed to [[MMAPI::Pet::Hooks::BeforeHeartPointsChange|API-MMAPI-Pet-Hooks-BeforeHeartPointsChange]].

## Functions

| Function | Description |
| -------- | ----------- |
| `double GetAmount() const` | Returns the heart-point delta the game is about to apply. |
| `void SetAmount(double amount)` | Replaces the heart-point delta passed to the game. |

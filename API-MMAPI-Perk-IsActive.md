# API: MMAPI::Perk::IsActive

> [[API Reference|API-Reference]] / [[MMAPI::Perk|API-MMAPI-Perk]]

Checks whether Ari has a perk active.

## Syntax

> Enum: [[MMAPI::Perk::Ids|API-MMAPI-Perk-Ids]]

```cpp
bool IsActive(MMAPI::Perk::Ids perk);
```

## Parameters

#### perk

The perk to check. Use one of the values from `MMAPI::Perk::Ids`.

## Usage

Use the `MMAPI::Perk::Ids` enum instead of passing a raw perk ID.

> Enum: [[MMAPI::Perk::Ids|API-MMAPI-Perk-Ids]]

```cpp
if (MMAPI::Perk::IsActive(MMAPI::Perk::Ids::Refreshing))
{
    // Ari has the Refreshing perk active.
}
```

> [!TIP]
> See [[MMAPI::Perk::Ids|API-MMAPI-Perk-Ids]] for the full list of supported perks.

> [!IMPORTANT]
> Requires [[MMAPI::Perk::Enable|API-MMAPI-Perk-Enable]] to have been called.

## Return Value

Returns `true` if the perk is active. Returns `false` if the perk is not active, or if the required context is unavailable.

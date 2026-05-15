# API: MMAPI::Equipment::EquipmentBonusContext

> [[API Reference|API-Reference]] / [[MMAPI::Equipment|API-MMAPI-Equipment]]

Context passed to [[MMAPI::Equipment::Hooks::AfterGetEquipmentBonus|API-MMAPI-Equipment-Hooks-AfterGetEquipmentBonus]].

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Functions

| Function | Description |
| -------- | ----------- |
| `MMAPI::Infusion::Ids GetInfusion() const` | Returns the infusion the game is computing the equipment bonus for. |
| `double GetBonusValue() const` | Returns the bonus value the game's get_equipment_bonus_from script produced (summed across every equipped piece carrying this infusion). |
| `void SetBonusValue(double value)` | Overrides the bonus value the game will see, set effects, set bonuses, etc. |

## Notes

MMAPI creates this context before calling your callback. Treat returned raw YYTK pointers as borrowed values.

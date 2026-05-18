# API: MMAPI::Input::Actions

> [[API Reference|API-Reference]] / [[MMAPI::Input|API-MMAPI-Input]]

Represents the game input action IDs used by MMAPI input hooks.

## Syntax

```cpp
enum class Actions : int
{
    LeftMouse           = 0,
    MoveUp              = 1,
    MoveDown            = 2,
    MoveLeft            = 3,
    MoveRight           = 4,
    Jump                = 5,
    Interact            = 6,
    SecondaryInteract   = 7,
    PickUpOne           = 8,
    OpenJournal         = 9,
    MenuBack            = 10,
    UseToolCharged      = 11,
    UseToolRepeated     = 12,
    CastPinnedSpell     = 13,
    Throw               = 14,
    Walk                = 15,
    Ride                = 16,
    OpenMapMenu         = 17,
    MenuTabRight        = 18,
    MenuTabLeft         = 19,
    NextPreset          = 20,
    LastPreset          = 21,
    ToolbarIncUp        = 22,
    ToolbarIncDown      = 23,
    RotateRight         = 24,
    RotateLeft          = 25,
    FurnitureUp         = 26,
    FurnitureDown       = 27,
    FurnitureLeft       = 28,
    FurnitureRight      = 29,
    NextToolbarTab      = 30,
    LastToolbarTab      = 31,
    SelectToolbarOne    = 32,
    SelectToolbarTwo    = 33,
    SelectToolbarThree  = 34,
    SelectToolbarFour   = 35,
    SelectToolbarFive   = 36,
    SelectToolbarSix    = 37,
    SelectToolbarSeven  = 38,
    SelectToolbarEight  = 39,
    SelectToolbarNine   = 40,
    SelectToolbarZero   = 41,
    ConfirmTextInput    = 42,
    ResetControls       = 43,
};
```

## Usage

Use `Actions` with input hook contexts.

> Enum: [[MMAPI::Input::Actions|API-MMAPI-Input-Actions]]

```cpp
if (ctx.GetAction() == MMAPI::Input::Actions::Interact)
{
    ctx.SetResult(false);
}
```

> [!IMPORTANT]
> The enum is the public API. MMAPI converts each enum value to the corresponding game input action ID.

## Notes

`Actions` values are passed to both `take_press@Input@Input` and `check_value@Input@Input`. `check_value` is mainly useful for movement actions (`MoveUp`, `MoveDown`, `MoveLeft`, `MoveRight`); other actions generally return `0`.

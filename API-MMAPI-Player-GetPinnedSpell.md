# API: MMAPI::Player::GetPinnedSpell

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Gets Ari's currently pinned spell.

## Syntax

> Enum: [[MMAPI::Spell::Ids|API-MMAPI-Spell-Ids]]

```cpp
std::optional<MMAPI::Spell::Ids> GetPinnedSpell();
```

## Usage

```cpp
auto spell = MMAPI::Player::GetPinnedSpell();
if (spell)
{
    MMAPI::Log::Info("Pinned spell: %d", static_cast<int>(*spell));
}
```

> [!IMPORTANT]
> Requires [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]] to have been called.

## Return Value

The pinned spell, or `std::nullopt` if the value is unavailable or outside the known spell range.

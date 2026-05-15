# API: MMAPI::Player::Cardinal

> [[API Reference|API-Reference]] / [[MMAPI::Player|API-MMAPI-Player]]

Represents the compass direction Ari can face.

## Syntax

```cpp
enum class Cardinal : int
{
    East  = 0,
    North = 1,
    West  = 2,
    South = 3,
};
```

## Values

| Enum Value | Game ID | Direction |
| ---------- | ------- | --------- |
| `East` | `0` | Right |
| `North` | `1` | Up |
| `West` | `2` | Left |
| `South` | `3` | Down |

## Usage

> Enum: [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]

```cpp
MMAPI::Player::FaceCardinal(MMAPI::Player::Cardinal::North);
```

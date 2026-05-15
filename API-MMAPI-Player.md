# API: MMAPI::Player

Contains player vitals, currency, state helpers, and player hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Player::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

## Pages

### Setup

- [`MMAPI::Player::Enable`](API-MMAPI-Player-Enable.md)

### Types And Contexts

- [`MMAPI::Player::AfterHealthChangeContext`](API-MMAPI-Player-AfterHealthChangeContext.md)
- [`MMAPI::Player::AfterShouldDieContext`](API-MMAPI-Player-AfterShouldDieContext.md)
- [`MMAPI::Player::AfterStaminaChangeContext`](API-MMAPI-Player-AfterStaminaChangeContext.md)
- [`MMAPI::Player::AfterUseActionContext`](API-MMAPI-Player-AfterUseActionContext.md)
- [`MMAPI::Player::BeforeHealthChangeContext`](API-MMAPI-Player-BeforeHealthChangeContext.md)
- [`MMAPI::Player::BeforeManaChangeContext`](API-MMAPI-Player-BeforeManaChangeContext.md)
- [`MMAPI::Player::BeforeStaminaChangeContext`](API-MMAPI-Player-BeforeStaminaChangeContext.md)
- [`MMAPI::Player::FaceDirContext`](API-MMAPI-Player-FaceDirContext.md)
- [`MMAPI::Player::HeldItemContext`](API-MMAPI-Player-HeldItemContext.md)
- [`MMAPI::Player::MoveSpeedContext`](API-MMAPI-Player-MoveSpeedContext.md)
- [`MMAPI::Player::NodeInteractionContext`](API-MMAPI-Player-NodeInteractionContext.md)
- [`MMAPI::Player::States`](API-MMAPI-Player-States.md)
- [`MMAPI::Player::ToolActionContext`](API-MMAPI-Player-ToolActionContext.md)

### Hooks

- [`MMAPI::Player::Hooks::AfterHealthChange`](API-MMAPI-Player-Hooks-AfterHealthChange.md)
- [`MMAPI::Player::Hooks::AfterHeldItem`](API-MMAPI-Player-Hooks-AfterHeldItem.md)
- [`MMAPI::Player::Hooks::AfterMoveSpeed`](API-MMAPI-Player-Hooks-AfterMoveSpeed.md)
- [`MMAPI::Player::Hooks::AfterShouldDie`](API-MMAPI-Player-Hooks-AfterShouldDie.md)
- [`MMAPI::Player::Hooks::AfterStaminaChange`](API-MMAPI-Player-Hooks-AfterStaminaChange.md)
- [`MMAPI::Player::Hooks::AfterToolAction`](API-MMAPI-Player-Hooks-AfterToolAction.md)
- [`MMAPI::Player::Hooks::AfterUseActionComplete`](API-MMAPI-Player-Hooks-AfterUseActionComplete.md)
- [`MMAPI::Player::Hooks::BeforeChopNode`](API-MMAPI-Player-Hooks-BeforeChopNode.md)
- [`MMAPI::Player::Hooks::BeforeFaceDir`](API-MMAPI-Player-Hooks-BeforeFaceDir.md)
- [`MMAPI::Player::Hooks::BeforeHealthChange`](API-MMAPI-Player-Hooks-BeforeHealthChange.md)
- [`MMAPI::Player::Hooks::BeforeManaChange`](API-MMAPI-Player-Hooks-BeforeManaChange.md)
- [`MMAPI::Player::Hooks::BeforePickNode`](API-MMAPI-Player-Hooks-BeforePickNode.md)
- [`MMAPI::Player::Hooks::BeforeStaminaChange`](API-MMAPI-Player-Hooks-BeforeStaminaChange.md)
- [`MMAPI::Player::Hooks::BeforeToolAction`](API-MMAPI-Player-Hooks-BeforeToolAction.md)

### Functions

- [`MMAPI::Player::ForEachState`](API-MMAPI-Player-ForEachState.md)
- [`MMAPI::Player::GetEssence`](API-MMAPI-Player-GetEssence.md)
- [`MMAPI::Player::GetHealth`](API-MMAPI-Player-GetHealth.md)
- [`MMAPI::Player::GetHeldItem`](API-MMAPI-Player-GetHeldItem.md)
- [`MMAPI::Player::GetHeldItemId`](API-MMAPI-Player-GetHeldItemId.md)
- [`MMAPI::Player::GetInvulnerabilityHits`](API-MMAPI-Player-GetInvulnerabilityHits.md)
- [`MMAPI::Player::GetMana`](API-MMAPI-Player-GetMana.md)
- [`MMAPI::Player::GetMaxHealth`](API-MMAPI-Player-GetMaxHealth.md)
- [`MMAPI::Player::GetMoveSpeed`](API-MMAPI-Player-GetMoveSpeed.md)
- [`MMAPI::Player::IsInState`](API-MMAPI-Player-IsInState.md)
- [`MMAPI::Player::ModifyEssence`](API-MMAPI-Player-ModifyEssence.md)
- [`MMAPI::Player::ModifyGold`](API-MMAPI-Player-ModifyGold.md)
- [`MMAPI::Player::ModifyHealth`](API-MMAPI-Player-ModifyHealth.md)
- [`MMAPI::Player::ModifyMana`](API-MMAPI-Player-ModifyMana.md)
- [`MMAPI::Player::ModifyMaxHealth`](API-MMAPI-Player-ModifyMaxHealth.md)
- [`MMAPI::Player::ModifyRenown`](API-MMAPI-Player-ModifyRenown.md)
- [`MMAPI::Player::ModifyStamina`](API-MMAPI-Player-ModifyStamina.md)
- [`MMAPI::Player::SetHealth`](API-MMAPI-Player-SetHealth.md)
- [`MMAPI::Player::SetMaxHealth`](API-MMAPI-Player-SetMaxHealth.md)
- [`MMAPI::Player::TryGetState`](API-MMAPI-Player-TryGetState.md)


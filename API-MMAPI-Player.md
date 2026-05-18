# API: MMAPI::Player

Contains player vitals, currency, state helpers, and player hooks.

## Header

```cpp
#include <MMAPI/MMAPI.hpp>
```

## Setup

Call `MMAPI::Player::Enable()` before using helpers that depend on live game state. Hook registration enables the namespace automatically.

> [!WARNING]
> Player getters that call through the game's GML scripts should be used from normal gameplay timing, such as Player hooks, room hooks, object callbacks, or other domain hooks that fire after the load transition has settled. Do not pull Player state synchronously from [[MMAPI::Game::Hooks::AfterGameActive|API-MMAPI-Game-Hooks-AfterGameActive]]; that hook fires at the first post-load weather resolution boundary, where room and asset state can still be unsettled.

## Pages

### Setup

- [[MMAPI::Player::Enable|API-MMAPI-Player-Enable]]

### Types And Contexts

- [[MMAPI::Player::AfterHealthChangeContext|API-MMAPI-Player-AfterHealthChangeContext]]
- [[MMAPI::Player::AfterShouldDieContext|API-MMAPI-Player-AfterShouldDieContext]]
- [[MMAPI::Player::AfterStaminaChangeContext|API-MMAPI-Player-AfterStaminaChangeContext]]
- [[MMAPI::Player::AfterUseActionContext|API-MMAPI-Player-AfterUseActionContext]]
- [[MMAPI::Player::BeforeHealthChangeContext|API-MMAPI-Player-BeforeHealthChangeContext]]
- [[MMAPI::Player::BeforeManaChangeContext|API-MMAPI-Player-BeforeManaChangeContext]]
- [[MMAPI::Player::BeforeStaminaChangeContext|API-MMAPI-Player-BeforeStaminaChangeContext]]
- [[MMAPI::Player::Cardinal|API-MMAPI-Player-Cardinal]]
- [[MMAPI::Player::FaceDirContext|API-MMAPI-Player-FaceDirContext]]
- [[MMAPI::Player::HeldItemContext|API-MMAPI-Player-HeldItemContext]]
- [[MMAPI::Player::MoveSpeedContext|API-MMAPI-Player-MoveSpeedContext]]
- [[MMAPI::Player::NodeInteractionContext|API-MMAPI-Player-NodeInteractionContext]]
- [[MMAPI::Player::Position|API-MMAPI-Player-Position]]
- [[MMAPI::Player::States|API-MMAPI-Player-States]]
- [[MMAPI::Player::Tool|API-MMAPI-Player-Tool]]
- [[MMAPI::Player::ToolActionContext|API-MMAPI-Player-ToolActionContext]]

### Hooks

- [[MMAPI::Player::Hooks::AfterHealthChange|API-MMAPI-Player-Hooks-AfterHealthChange]]
- [[MMAPI::Player::Hooks::AfterHeldItem|API-MMAPI-Player-Hooks-AfterHeldItem]]
- [[MMAPI::Player::Hooks::AfterMoveSpeed|API-MMAPI-Player-Hooks-AfterMoveSpeed]]
- [[MMAPI::Player::Hooks::AfterShouldDie|API-MMAPI-Player-Hooks-AfterShouldDie]]
- [[MMAPI::Player::Hooks::AfterStaminaChange|API-MMAPI-Player-Hooks-AfterStaminaChange]]
- [[MMAPI::Player::Hooks::AfterToolAction|API-MMAPI-Player-Hooks-AfterToolAction]]
- [[MMAPI::Player::Hooks::AfterUseActionComplete|API-MMAPI-Player-Hooks-AfterUseActionComplete]]
- [[MMAPI::Player::Hooks::BeforeChopNode|API-MMAPI-Player-Hooks-BeforeChopNode]]
- [[MMAPI::Player::Hooks::BeforeFaceDir|API-MMAPI-Player-Hooks-BeforeFaceDir]]
- [[MMAPI::Player::Hooks::BeforeHealthChange|API-MMAPI-Player-Hooks-BeforeHealthChange]]
- [[MMAPI::Player::Hooks::BeforeManaChange|API-MMAPI-Player-Hooks-BeforeManaChange]]
- [[MMAPI::Player::Hooks::BeforePickNode|API-MMAPI-Player-Hooks-BeforePickNode]]
- [[MMAPI::Player::Hooks::BeforeStaminaChange|API-MMAPI-Player-Hooks-BeforeStaminaChange]]
- [[MMAPI::Player::Hooks::BeforeToolAction|API-MMAPI-Player-Hooks-BeforeToolAction]]

### Functions

- [[MMAPI::Player::CardinalToDegrees|API-MMAPI-Player-CardinalToDegrees]]
- [[MMAPI::Player::FaceCardinal|API-MMAPI-Player-FaceCardinal]]
- [[MMAPI::Player::FaceDir|API-MMAPI-Player-FaceDir]]
- [[MMAPI::Player::ForEachState|API-MMAPI-Player-ForEachState]]
- [[MMAPI::Player::ForEachTool|API-MMAPI-Player-ForEachTool]]
- [[MMAPI::Player::GetEssence|API-MMAPI-Player-GetEssence]]
- [[MMAPI::Player::GetHealth|API-MMAPI-Player-GetHealth]]
- [[MMAPI::Player::GetHeldItem|API-MMAPI-Player-GetHeldItem]]
- [[MMAPI::Player::GetHeldItemId|API-MMAPI-Player-GetHeldItemId]]
- [[MMAPI::Player::GetInvulnerabilityHits|API-MMAPI-Player-GetInvulnerabilityHits]]
- [[MMAPI::Player::GetMana|API-MMAPI-Player-GetMana]]
- [[MMAPI::Player::GetMaxHealth|API-MMAPI-Player-GetMaxHealth]]
- [[MMAPI::Player::GetMoveSpeed|API-MMAPI-Player-GetMoveSpeed]]
- [[MMAPI::Player::GetPinnedSpell|API-MMAPI-Player-GetPinnedSpell]]
- [[MMAPI::Player::GetPosition|API-MMAPI-Player-GetPosition]]
- [[MMAPI::Player::GetStamina|API-MMAPI-Player-GetStamina]]
- [[MMAPI::Player::IsInState|API-MMAPI-Player-IsInState]]
- [[MMAPI::Player::ModifyEssence|API-MMAPI-Player-ModifyEssence]]
- [[MMAPI::Player::ModifyGold|API-MMAPI-Player-ModifyGold]]
- [[MMAPI::Player::ModifyHealth|API-MMAPI-Player-ModifyHealth]]
- [[MMAPI::Player::ModifyInvulnerabilityHits|API-MMAPI-Player-ModifyInvulnerabilityHits]]
- [[MMAPI::Player::ModifyMana|API-MMAPI-Player-ModifyMana]]
- [[MMAPI::Player::ModifyMaxHealth|API-MMAPI-Player-ModifyMaxHealth]]
- [[MMAPI::Player::ModifyRenown|API-MMAPI-Player-ModifyRenown]]
- [[MMAPI::Player::ModifyStamina|API-MMAPI-Player-ModifyStamina]]
- [[MMAPI::Player::SetCardinal|API-MMAPI-Player-SetCardinal]]
- [[MMAPI::Player::SetHealth|API-MMAPI-Player-SetHealth]]
- [[MMAPI::Player::SetInvulnerabilityHits|API-MMAPI-Player-SetInvulnerabilityHits]]
- [[MMAPI::Player::SetMaxHealth|API-MMAPI-Player-SetMaxHealth]]
- [[MMAPI::Player::SetPosition|API-MMAPI-Player-SetPosition]]
- [[MMAPI::Player::TryGetState|API-MMAPI-Player-TryGetState]]


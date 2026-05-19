# API Reference

Use this page to find the MMAPI namespace that matches the game system you want to work with.

## Setup And Shared State

| Namespace | Summary |
| --------- | ------- |
| [MMAPI::Config](API-MMAPI-Config) | JSON config file helpers. |
| [MMAPI::CrossMod](API-MMAPI-CrossMod) | Shared struct helpers for cross-mod data. |
| [MMAPI::Log](API-MMAPI-Log) | MMAPI logging configuration, message output, and diagnostics. |
| [MMAPI::ModSave](API-MMAPI-ModSave) | Per-save mod data file helpers. |

## Game Flow And World State

| Namespace | Summary |
| --------- | ------- |
| [MMAPI::Anchor](API-MMAPI-Anchor) | Per-frame world update callbacks from the game's Anchor begin-step. |
| [MMAPI::Calendar](API-MMAPI-Calendar) | Calendar, season, weekday, and clock state helpers. |
| [MMAPI::Dates](API-MMAPI-Dates) | Date metadata, eligibility overrides, date starting, and date run hooks. |
| [MMAPI::Dungeon](API-MMAPI-Dungeon) | Dungeon rooms, floor state, ladder spawning, and dungeon flow hooks. |
| [MMAPI::Game](API-MMAPI-Game) | Game lifecycle, saves, rooms, audio, stores, notifications, and XP values. |
| [MMAPI::Grid](API-MMAPI-Grid) | Location grid daily progression helpers. |
| [MMAPI::Location](API-MMAPI-Location) | Location identifiers, current location state, teleporting, and room transitions. |
| [MMAPI::Quest](API-MMAPI-Quest) | Quest log state, active quest helpers, and quest start/complete hooks. |
| [MMAPI::RequestBoard](API-MMAPI-RequestBoard) | Request board entries, posted requests, read state, and request accept hooks. |
| [MMAPI::Room](API-MMAPI-Room) | Active-room object and instance iteration helpers. |
| [MMAPI::Schedule](API-MMAPI-Schedule) | NPC schedule names, current schedule state, and schedule hooks. |
| [MMAPI::Weather](API-MMAPI-Weather) | Weather identifiers, current weather state, and weather hooks. |

## Player, Actors, And Progression

| Namespace | Summary |
| --------- | ------- |
| [MMAPI::Animal](API-MMAPI-Animal) | Farm animal state, ranch actions, animal XP, and animal hooks. |
| [MMAPI::Damage](API-MMAPI-Damage) | Damage packet and damage result hooks. |
| [MMAPI::Monster](API-MMAPI-Monster) | Monster identifiers, spawning, drawing, live instance helpers, and monster hooks. |
| [MMAPI::NPC](API-MMAPI-NPC) | NPC identifiers, gift preferences, friendship, location, activity, and NPC hooks. |
| [MMAPI::Perk](API-MMAPI-Perk) | Perk identifiers and active-perk checks. |
| [MMAPI::Pet](API-MMAPI-Pet) | Pet singleton state, jobs, care flags, location, and pet hooks. |
| [MMAPI::Player](API-MMAPI-Player) | Player vitals, resources, held item, movement, state, and action hooks. |
| [MMAPI::Skill](API-MMAPI-Skill) | Skill identifiers and experience helpers. |
| [MMAPI::Spell](API-MMAPI-Spell) | Spell identifiers, spell costs, casting, and spell hooks. |
| [MMAPI::StatusEffect](API-MMAPI-StatusEffect) | Status effect identifiers, registration, cancellation, and status hooks. |

## Items, Crafting, And Objects

| Namespace | Summary |
| --------- | ------- |
| [MMAPI::Archaeology](API-MMAPI-Archaeology) | Artifact selection hooks and archaeology helpers. |
| [MMAPI::Crafting](API-MMAPI-Crafting) | Crafting menu state, recipe checks, maximum craft counts, and component costs. |
| [MMAPI::Equipment](API-MMAPI-Equipment) | Equipment and infusion bonus calculation hooks. |
| [MMAPI::Infusion](API-MMAPI-Infusion) | Infusion identifiers and iteration helpers. |
| [MMAPI::Inventory](API-MMAPI-Inventory) | Inventory item counts, item removal, and slot removal hooks. |
| [MMAPI::Item](API-MMAPI-Item) | Item prototypes, item data, item values, drops, and item hooks. |
| [MMAPI::Mail](API-MMAPI-Mail) | Mail existence and send helpers. |
| [MMAPI::Object](API-MMAPI-Object) | Object lookup, furniture placement, object erasing, and node rendering hooks. |
| [MMAPI::Recipe](API-MMAPI-Recipe) | Recipe unlocks, component requirements, and generated infusions. |
| [MMAPI::Renown](API-MMAPI-Renown) | Renown points and renown level helpers. |

## UI, Text, And Presentation

| Namespace | Summary |
| --------- | ------- |
| [MMAPI::Bark](API-MMAPI-Bark) | Player bark popup text, icon, and display helpers. |
| [MMAPI::Cosmetic](API-MMAPI-Cosmetic) | Cosmetic unlock and equipped-state helpers. |
| [MMAPI::Cutscene](API-MMAPI-Cutscene) | Cutscene state helpers. |
| [MMAPI::Display](API-MMAPI-Display) | Display resize, HUD visibility, GUI drawing, and visual effect hooks. |
| [MMAPI::Gossip](API-MMAPI-Gossip) | Gossip menu state and selection hooks. |
| [MMAPI::Text](API-MMAPI-Text) | Localization, textboxes, conversations, and text playback hooks. |
| [MMAPI::ToolbarMenu](API-MMAPI-ToolbarMenu) | Toolbar menu refresh helpers. |
| [MMAPI::Tutorial](API-MMAPI-Tutorial) | Tutorial identifiers and tutorial state helpers. |
| [MMAPI::VitalsMenu](API-MMAPI-VitalsMenu) | HUD health bar display helpers. |

## World Objects And Encounters

| Namespace | Summary |
| --------- | ------- |
| [MMAPI::Bug](API-MMAPI-Bug) | Bug spawning helpers and bug spawn hooks. |
| [MMAPI::Fish](API-MMAPI-Fish) | Fishing and diving reward flow hooks, plus live fish instance helpers. |
| [MMAPI::Instance](API-MMAPI-Instance) | Game object instance helpers, interaction hooks, and object-call hooks. |

## Input And Low-Level Helpers

| Namespace | Summary |
| --------- | ------- |
| [MMAPI::Engine](API-MMAPI-Engine) | Low-level GameMaker and YYTK helper functions. |
| [MMAPI::Input](API-MMAPI-Input) | Typed keybind helpers and game input hooks. |
| [MMAPI::Math](API-MMAPI-Math) | GameMaker-backed math helpers. |
| [MMAPI::T2](API-MMAPI-T2) | T2 key and world-fact read helpers. |

# API: MMAPI::Instance::Objects

> [[API Reference|API-Reference]] / [[MMAPI::Instance|API-MMAPI-Instance]]

Enum identifying well-known game objects, used by [[Instance::Hooks::OnObjectCall|API-MMAPI-Instance-Hooks-OnObjectCall]].

## Categories

**Player**
- `Ari`

**World**
- `AssetObject`, `Bug`, `Door`, `FarmBell`, `Fish`, `WorldFountain`

`Fish` targets the game's fish object used by active fishing encounters.

**Monsters**
- `MonsterBarrel`, `MonsterBat`, `MonsterBatSonicAttack`, `MonsterBatSonicBoom`, `MonsterCat`, `MonsterClod`, `MonsterClodBomb`, `MonsterClodProjectile`, `MonsterEnchantern`, `MonsterEnchanternProjectile`, `MonsterMimic`, `MonsterMite`, `MonsterMiteSecondary`, `MonsterRockStack`, `MonsterSap`, `MonsterShroom`, `MonsterSpirit`, `MonsterSpiritProjectile`, `MonsterStars`, `MonsterStatue`, `MonsterTome`

Monster entries target the concrete `obj_monster_*` objects. There is no generic `Monster` enum value; register for the specific monster object you need, or use the string overload for objects not listed here.

**Dungeon**
- `Dragonshrine`, `DungeonElevator`, `DungeonLadderDown`, `DungeonRitualAltar`

**NPCs** (matches [[NPC::Ids|API-MMAPI-NPC-Ids]])
- `Adeline`, `Balor`, `Caldarus`, `Celine`, `Darcy`, `Dell`, `Dozy`, `Eiland`, `Elsie`, `Errol`, `Hayden`, `Hemlock`, `Henrietta`, `Holt`, `Josephine`, `Juniper`, `Landen`, `Louis`, `Luc`, `Maple`, `March`, `Merri`, `Nora`, `Olric`, `Reina`, `Ryis`, `Seridia`, `Stillwell`, `Taliferro`, `Terithia`, `Valen`, `Vera`, `Wheedle`, `Zorel`

## Usage

> Enum: [[MMAPI::Instance::Objects|API-MMAPI-Instance-Objects]]

```cpp
MMAPI::Instance::Hooks::OnObjectCall(MMAPI::Instance::Objects::Ari, HandleAri);
MMAPI::Instance::Hooks::OnObjectCall(MMAPI::Instance::Objects::FarmBell, HandleFarmBell);
MMAPI::Instance::Hooks::OnObjectCall(MMAPI::Instance::Objects::MonsterBat, HandleBat);
```

For game objects not in the enum, use the string-based overload of `OnObjectCall`:

```cpp
MMAPI::Instance::Hooks::OnObjectCall("obj_some_other_object", HandleSomeOtherObject);
```

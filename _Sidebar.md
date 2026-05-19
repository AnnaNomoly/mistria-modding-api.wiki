## Quick Access

- [[Home]]
- [[API Reference|API-Reference]]
- [[Quick Start|QuickStart]]
- [[MMAPI::Initialize|API-MMAPI-Initialize]]
- [[MMAPI::Log|API-MMAPI-Log]]
- [[MMAPI::Status|API-MMAPI-Status]]
- [[MMAPI Version Constants|API-MMAPI-Version]]

## API Reference

<details>
<summary><strong>Setup And Shared State</strong></summary>

> <details>
> <summary>MMAPI::Config</summary>
>
> - [[Overview|API-MMAPI-Config]]
> - [[GetConfigPath|API-MMAPI-Config-GetConfigPath]]
> - [[GetValue|API-MMAPI-Config-GetValue]]
> - [[Load|API-MMAPI-Config-Load]]
> - [[Save|API-MMAPI-Config-Save]]
>
> </details>

> <details>
> <summary>MMAPI::CrossMod</summary>
>
> - [[Overview|API-MMAPI-CrossMod]]
> - [[GetOrCreateMyStruct|API-MMAPI-CrossMod-GetOrCreateMyStruct]]
> - [[GetOrCreateRoot|API-MMAPI-CrossMod-GetOrCreateRoot]]
> - [[TryGetModStruct|API-MMAPI-CrossMod-TryGetModStruct]]
>
> </details>

> <details>
> <summary>MMAPI::Log</summary>
>
> - [[Overview|API-MMAPI-Log]]
> - [[Debug|API-MMAPI-Log-Debug]]
> - [[DebugFile|API-MMAPI-Log-DebugFile]]
> - [[DumpDependencyGraphFlat|API-MMAPI-Log-DumpDependencyGraphFlat]]
> - [[DumpDependencyGraphTree|API-MMAPI-Log-DumpDependencyGraphTree]]
> - [[Error|API-MMAPI-Log-Error]]
> - [[GetFilePath|API-MMAPI-Log-GetFilePath]]
> - [[GetLevel|API-MMAPI-Log-GetLevel]]
> - [[GetSinks|API-MMAPI-Log-GetSinks]]
> - [[Info|API-MMAPI-Log-Info]]
> - [[Level|API-MMAPI-Log-Level]]
> - [[SetFilePath|API-MMAPI-Log-SetFilePath]]
> - [[SetLevel|API-MMAPI-Log-SetLevel]]
> - [[SetSinks|API-MMAPI-Log-SetSinks]]
> - [[Sinks|API-MMAPI-Log-Sinks]]
> - [[Trace|API-MMAPI-Log-Trace]]
> - [[Warn|API-MMAPI-Log-Warn]]
>
> </details>

> <details>
> <summary>MMAPI::ModSave</summary>
>
> - [[Overview|API-MMAPI-ModSave]]
> - [[Delete|API-MMAPI-ModSave-Delete]]
> - [[GetPath|API-MMAPI-ModSave-GetPath]]
> - [[Read|API-MMAPI-ModSave-Read]]
> - [[Write|API-MMAPI-ModSave-Write]]
>
> </details>

</details>

<details>
<summary><strong>Game Flow And World State</strong></summary>

> <details>
> <summary>MMAPI::Anchor</summary>
>
> - [[Overview|API-MMAPI-Anchor]]
> - [[Enable|API-MMAPI-Anchor-Enable]]
> - [[Hooks::BeforeBeginStep|API-MMAPI-Anchor-Hooks-BeforeBeginStep]]
>
> </details>

> <details>
> <summary>MMAPI::Calendar</summary>
>
> - [[Overview|API-MMAPI-Calendar]]
> - [[ClockUpdateContext|API-MMAPI-Calendar-ClockUpdateContext]]
> - [[Enable|API-MMAPI-Calendar-Enable]]
> - [[ForEachSeason|API-MMAPI-Calendar-ForEachSeason]]
> - [[ForEachWeekday|API-MMAPI-Calendar-ForEachWeekday]]
> - [[GetCurrentTimeInSeconds|API-MMAPI-Calendar-GetCurrentTimeInSeconds]]
> - [[GetDay|API-MMAPI-Calendar-GetDay]]
> - [[GetUnifiedTime|API-MMAPI-Calendar-GetUnifiedTime]]
> - [[GetYear|API-MMAPI-Calendar-GetYear]]
> - [[Hooks::AfterClockUpdate|API-MMAPI-Calendar-Hooks-AfterClockUpdate]]
> - [[Hooks::BeforeClockUpdate|API-MMAPI-Calendar-Hooks-BeforeClockUpdate]]
> - [[IsDay|API-MMAPI-Calendar-IsDay]]
> - [[IsInTimeRange|API-MMAPI-Calendar-IsInTimeRange]]
> - [[IsNight|API-MMAPI-Calendar-IsNight]]
> - [[IsSeason|API-MMAPI-Calendar-IsSeason]]
> - [[IsWeekday|API-MMAPI-Calendar-IsWeekday]]
> - [[Seasons|API-MMAPI-Calendar-Seasons]]
> - [[TryGetSeason|API-MMAPI-Calendar-TryGetSeason]]
> - [[TryGetWeekday|API-MMAPI-Calendar-TryGetWeekday]]
> - [[TrySeasonFromInternalName|API-MMAPI-Calendar-TrySeasonFromInternalName]]
> - [[TryWeekdayFromInternalName|API-MMAPI-Calendar-TryWeekdayFromInternalName]]
> - [[Weekdays|API-MMAPI-Calendar-Weekdays]]
>
> </details>

> <details>
> <summary>MMAPI::Dates</summary>
>
> - [[Overview|API-MMAPI-Dates]]
> - [[AfterRunDateContext|API-MMAPI-Dates-AfterRunDateContext]]
> - [[BeforeRunDateContext|API-MMAPI-Dates-BeforeRunDateContext]]
> - [[ClearAriEligibilityOverride|API-MMAPI-Dates-ClearAriEligibilityOverride]]
> - [[ClearCanGoOnDatesOverride|API-MMAPI-Dates-ClearCanGoOnDatesOverride]]
> - [[ClearNpcEligibilityOverride|API-MMAPI-Dates-ClearNpcEligibilityOverride]]
> - [[ClearOutfitOverride|API-MMAPI-Dates-ClearOutfitOverride]]
> - [[Enable|API-MMAPI-Dates-Enable]]
> - [[ForEachId|API-MMAPI-Dates-ForEachId]]
> - [[GetCutsceneName|API-MMAPI-Dates-GetCutsceneName]]
> - [[GetDescription|API-MMAPI-Dates-GetDescription]]
> - [[GetName|API-MMAPI-Dates-GetName]]
> - [[GetOutfitForDate|API-MMAPI-Dates-GetOutfitForDate]]
> - [[Hooks::AfterRunDate|API-MMAPI-Dates-Hooks-AfterRunDate]]
> - [[Hooks::BeforeRunDate|API-MMAPI-Dates-Hooks-BeforeRunDate]]
> - [[Ids|API-MMAPI-Dates-Ids]]
> - [[IsAriEligibleForDate|API-MMAPI-Dates-IsAriEligibleForDate]]
> - [[IsNpcEligibleForDate|API-MMAPI-Dates-IsNpcEligibleForDate]]
> - [[SetAriEligibilityOverride|API-MMAPI-Dates-SetAriEligibilityOverride]]
> - [[SetCanGoOnDatesOverride|API-MMAPI-Dates-SetCanGoOnDatesOverride]]
> - [[SetNpcEligibilityOverride|API-MMAPI-Dates-SetNpcEligibilityOverride]]
> - [[SetOutfitOverride|API-MMAPI-Dates-SetOutfitOverride]]
> - [[Start|API-MMAPI-Dates-Start]]
>
> </details>

> <details>
> <summary>MMAPI::Dungeon</summary>
>
> - [[Overview|API-MMAPI-Dungeon]]
> - [[DungeonRoomStartContext|API-MMAPI-Dungeon-DungeonRoomStartContext]]
> - [[Enable|API-MMAPI-Dungeon-Enable]]
> - [[EnterDungeon|API-MMAPI-Dungeon-EnterDungeon]]
> - [[GetFloorNumber|API-MMAPI-Dungeon-GetFloorNumber]]
> - [[Hooks::AfterDungeonRoomStart|API-MMAPI-Dungeon-Hooks-AfterDungeonRoomStart]]
> - [[Hooks::BeforeSpawnLadder|API-MMAPI-Dungeon-Hooks-BeforeSpawnLadder]]
> - [[IsCurrentRoomDungeonFloor|API-MMAPI-Dungeon-IsCurrentRoomDungeonFloor]]
> - [[IsDungeonRoom|API-MMAPI-Dungeon-IsDungeonRoom]]
> - [[SpawnLadder|API-MMAPI-Dungeon-SpawnLadder]]
> - [[SpawnLadderContext|API-MMAPI-Dungeon-SpawnLadderContext]]
>
> </details>

> <details>
> <summary>MMAPI::Game</summary>
>
> - [[Overview|API-MMAPI-Game]]
> - [[AfterStoreMenuAddItemContext|API-MMAPI-Game-AfterStoreMenuAddItemContext]]
> - [[BeforeErrorContext|API-MMAPI-Game-BeforeErrorContext]]
> - [[CreateNotification|API-MMAPI-Game-CreateNotification]]
> - [[CurrentRoomNameContains|API-MMAPI-Game-CurrentRoomNameContains]]
> - [[Enable|API-MMAPI-Game-Enable]]
> - [[ForEachXpValue|API-MMAPI-Game-ForEachXpValue]]
> - [[GetCurrentRoomName|API-MMAPI-Game-GetCurrentRoomName]]
> - [[GetXpValue|API-MMAPI-Game-GetXpValue]]
> - [[Hooks::AfterEndDay|API-MMAPI-Game-Hooks-AfterEndDay]]
> - [[Hooks::AfterGameActive|API-MMAPI-Game-Hooks-AfterGameActive]]
> - [[Hooks::AfterJournalMenuClose|API-MMAPI-Game-Hooks-AfterJournalMenuClose]]
> - [[Hooks::AfterJournalMenuOpen|API-MMAPI-Game-Hooks-AfterJournalMenuOpen]]
> - [[Hooks::AfterLoadGame|API-MMAPI-Game-Hooks-AfterLoadGame]]
> - [[Hooks::AfterStoreMenuAddItem|API-MMAPI-Game-Hooks-AfterStoreMenuAddItem]]
> - [[Hooks::AfterStoreMenuClose|API-MMAPI-Game-Hooks-AfterStoreMenuClose]]
> - [[Hooks::AfterStoreMenuOpen|API-MMAPI-Game-Hooks-AfterStoreMenuOpen]]
> - [[Hooks::BeforeError|API-MMAPI-Game-Hooks-BeforeError]]
> - [[Hooks::BeforeNewDay|API-MMAPI-Game-Hooks-BeforeNewDay]]
> - [[Hooks::BeforePlayAudio|API-MMAPI-Game-Hooks-BeforePlayAudio]]
> - [[Hooks::BeforeSaveGame|API-MMAPI-Game-Hooks-BeforeSaveGame]]
> - [[Hooks::BeforeSetupMainScreen|API-MMAPI-Game-Hooks-BeforeSetupMainScreen]]
> - [[IsCurrentRoom|API-MMAPI-Game-IsCurrentRoom]]
> - [[IsLoadingSave|API-MMAPI-Game-IsLoadingSave]]
> - [[IsPaused|API-MMAPI-Game-IsPaused]]
> - [[IsRoomReady|API-MMAPI-Game-IsRoomReady]]
> - [[LoadGameContext|API-MMAPI-Game-LoadGameContext]]
> - [[PlayAudioContext|API-MMAPI-Game-PlayAudioContext]]
> - [[SaveGameContext|API-MMAPI-Game-SaveGameContext]]
> - [[SellShippingBinItems|API-MMAPI-Game-SellShippingBinItems]]
> - [[StopSceneAudio|API-MMAPI-Game-StopSceneAudio]]
> - [[WindowHasFocus|API-MMAPI-Game-WindowHasFocus]]
> - [[XpValues|API-MMAPI-Game-XpValues]]
>
> </details>

> <details>
> <summary>MMAPI::Grid</summary>
>
> - [[Overview|API-MMAPI-Grid]]
> - [[AdvanceDay|API-MMAPI-Grid-AdvanceDay]]
>
> </details>

> <details>
> <summary>MMAPI::Location</summary>
>
> - [[Overview|API-MMAPI-Location]]
> - [[AfterGoToRoomContext|API-MMAPI-Location-AfterGoToRoomContext]]
> - [[BeforeGoToRoomContext|API-MMAPI-Location-BeforeGoToRoomContext]]
> - [[Enable|API-MMAPI-Location-Enable]]
> - [[ForEachId|API-MMAPI-Location-ForEachId]]
> - [[GetInternalName|API-MMAPI-Location-GetInternalName]]
> - [[Hooks::AfterGoToRoom|API-MMAPI-Location-Hooks-AfterGoToRoom]]
> - [[Hooks::AfterShowRoomTitle|API-MMAPI-Location-Hooks-AfterShowRoomTitle]]
> - [[Hooks::BeforeGoToRoom|API-MMAPI-Location-Hooks-BeforeGoToRoom]]
> - [[Ids|API-MMAPI-Location-Ids]]
> - [[IsCurrentLocation|API-MMAPI-Location-IsCurrentLocation]]
> - [[IsCurrentLocationIndoors|API-MMAPI-Location-IsCurrentLocationIndoors]]
> - [[IsCurrentLocationOutdoors|API-MMAPI-Location-IsCurrentLocationOutdoors]]
> - [[IsIndoors|API-MMAPI-Location-IsIndoors]]
> - [[IsOutdoors|API-MMAPI-Location-IsOutdoors]]
> - [[LocationIdToString|API-MMAPI-Location-LocationIdToString]]
> - [[TeleportAri|API-MMAPI-Location-TeleportAri]]
> - [[TryFromInternalName|API-MMAPI-Location-TryFromInternalName]]
> - [[TryGetCurrentLocation|API-MMAPI-Location-TryGetCurrentLocation]]
>
> </details>

> <details>
> <summary>MMAPI::Quest</summary>
>
> - [[Overview|API-MMAPI-Quest]]
> - [[AfterQuestCompleteContext|API-MMAPI-Quest-AfterQuestCompleteContext]]
> - [[BeforeQuestStartContext|API-MMAPI-Quest-BeforeQuestStartContext]]
> - [[Enable|API-MMAPI-Quest-Enable]]
> - [[GetActiveQuests|API-MMAPI-Quest-GetActiveQuests]]
> - [[GetCurrentStage|API-MMAPI-Quest-GetCurrentStage]]
> - [[Hooks::AfterQuestComplete|API-MMAPI-Quest-Hooks-AfterQuestComplete]]
> - [[Hooks::BeforeQuestStart|API-MMAPI-Quest-Hooks-BeforeQuestStart]]
> - [[IsActive|API-MMAPI-Quest-IsActive]]
> - [[State|API-MMAPI-Quest-State]]
>
> </details>

> <details>
> <summary>MMAPI::RequestBoard</summary>
>
> - [[Overview|API-MMAPI-RequestBoard]]
> - [[AfterAcceptRequestContext|API-MMAPI-RequestBoard-AfterAcceptRequestContext]]
> - [[BeforeAcceptRequestContext|API-MMAPI-RequestBoard-BeforeAcceptRequestContext]]
> - [[Enable|API-MMAPI-RequestBoard-Enable]]
> - [[GetActiveRequestIds|API-MMAPI-RequestBoard-GetActiveRequestIds]]
> - [[HasActiveRequests|API-MMAPI-RequestBoard-HasActiveRequests]]
> - [[HasEntry|API-MMAPI-RequestBoard-HasEntry]]
> - [[Hooks::AfterAcceptRequest|API-MMAPI-RequestBoard-Hooks-AfterAcceptRequest]]
> - [[Hooks::BeforeAcceptRequest|API-MMAPI-RequestBoard-Hooks-BeforeAcceptRequest]]
> - [[IsRequestRead|API-MMAPI-RequestBoard-IsRequestRead]]
>
> </details>

> <details>
> <summary>MMAPI::Schedule</summary>
>
> - [[Overview|API-MMAPI-Schedule]]
> - [[AfterScheduleEndContext|API-MMAPI-Schedule-AfterScheduleEndContext]]
> - [[BeforeScheduleStartContext|API-MMAPI-Schedule-BeforeScheduleStartContext]]
> - [[Enable|API-MMAPI-Schedule-Enable]]
> - [[GetCurrentAction|API-MMAPI-Schedule-GetCurrentAction]]
> - [[GetCurrentDestination|API-MMAPI-Schedule-GetCurrentDestination]]
> - [[GetCurrentSchedule|API-MMAPI-Schedule-GetCurrentSchedule]]
> - [[HasArrivedAtDestination|API-MMAPI-Schedule-HasArrivedAtDestination]]
> - [[Hooks::AfterScheduleEnd|API-MMAPI-Schedule-Hooks-AfterScheduleEnd]]
> - [[Hooks::BeforeScheduleStart|API-MMAPI-Schedule-Hooks-BeforeScheduleStart]]
> - [[ListScheduleNames|API-MMAPI-Schedule-ListScheduleNames]]
>
> </details>

> <details>
> <summary>MMAPI::Room</summary>
>
> - [[Overview|API-MMAPI-Room]]
> - [[ContainsObject|API-MMAPI-Room-ContainsObject]]
> - [[FindObjectPositions|API-MMAPI-Room-FindObjectPositions]]
> - [[ForEachActiveInstance|API-MMAPI-Room-ForEachActiveInstance]]
> - [[ForEachObjectNode|API-MMAPI-Room-ForEachObjectNode]]
> - [[ForEachObjectNodeWhere|API-MMAPI-Room-ForEachObjectNodeWhere]]
>
> </details>

> <details>
> <summary>MMAPI::Weather</summary>
>
> - [[Overview|API-MMAPI-Weather]]
> - [[AfterGetWeatherContext|API-MMAPI-Weather-AfterGetWeatherContext]]
> - [[AfterRoomStartContext|API-MMAPI-Weather-AfterRoomStartContext]]
> - [[Enable|API-MMAPI-Weather-Enable]]
> - [[ForEachId|API-MMAPI-Weather-ForEachId]]
> - [[Hooks::AfterGetWeather|API-MMAPI-Weather-Hooks-AfterGetWeather]]
> - [[Hooks::AfterRoomStart|API-MMAPI-Weather-Hooks-AfterRoomStart]]
> - [[Hooks::BeforeGetWeather|API-MMAPI-Weather-Hooks-BeforeGetWeather]]
> - [[Ids|API-MMAPI-Weather-Ids]]
> - [[IsSunny|API-MMAPI-Weather-IsSunny]]
> - [[IsWeather|API-MMAPI-Weather-IsWeather]]
> - [[TryFromInternalName|API-MMAPI-Weather-TryFromInternalName]]
> - [[TryGetWeather|API-MMAPI-Weather-TryGetWeather]]
>
> </details>

</details>

<details>
<summary><strong>Player, Actors, And Progression</strong></summary>

> <details>
> <summary>MMAPI::Animal</summary>
>
> - [[Overview|API-MMAPI-Animal]]
> - [[Enable|API-MMAPI-Animal-Enable]]
> - [[ForEachAnimal|API-MMAPI-Animal-ForEachAnimal]]
> - [[ForEachXpValue|API-MMAPI-Animal-ForEachXpValue]]
> - [[GetAllAnimals|API-MMAPI-Animal-GetAllAnimals]]
> - [[GetAnimalCount|API-MMAPI-Animal-GetAnimalCount]]
> - [[GetHeartPoints|API-MMAPI-Animal-GetHeartPoints]]
> - [[GetXpValue|API-MMAPI-Animal-GetXpValue]]
> - [[GetXpValueOrDefault|API-MMAPI-Animal-GetXpValueOrDefault]]
> - [[HasBeenPet|API-MMAPI-Animal-HasBeenPet]]
> - [[HasEaten|API-MMAPI-Animal-HasEaten]]
> - [[HeartPointsChangedContext|API-MMAPI-Animal-HeartPointsChangedContext]]
> - [[Hooks::AfterPet|API-MMAPI-Animal-Hooks-AfterPet]]
> - [[Hooks::AfterPutDown|API-MMAPI-Animal-Hooks-AfterPutDown]]
> - [[Hooks::BeforeHeartPointsChange|API-MMAPI-Animal-Hooks-BeforeHeartPointsChange]]
> - [[ModifyHeartPoints|API-MMAPI-Animal-ModifyHeartPoints]]
> - [[RingBellIn|API-MMAPI-Animal-RingBellIn]]
> - [[RingBellOut|API-MMAPI-Animal-RingBellOut]]
> - [[SetHasBeenPet|API-MMAPI-Animal-SetHasBeenPet]]
> - [[SetHasEaten|API-MMAPI-Animal-SetHasEaten]]
> - [[SetHeartPoints|API-MMAPI-Animal-SetHeartPoints]]
> - [[SpawnShinyBeads|API-MMAPI-Animal-SpawnShinyBeads]]
> - [[XpValues|API-MMAPI-Animal-XpValues]]
>
> </details>

> <details>
> <summary>MMAPI::Damage</summary>
>
> - [[Overview|API-MMAPI-Damage]]
> - [[AfterDamageContext|API-MMAPI-Damage-AfterDamageContext]]
> - [[BeforeDamageContext|API-MMAPI-Damage-BeforeDamageContext]]
> - [[Enable|API-MMAPI-Damage-Enable]]
> - [[Hooks::AfterDamage|API-MMAPI-Damage-Hooks-AfterDamage]]
> - [[Hooks::BeforeDamage|API-MMAPI-Damage-Hooks-BeforeDamage]]
>
> </details>

> <details>
> <summary>MMAPI::Monster</summary>
>
> - [[Overview|API-MMAPI-Monster]]
> - [[Categories|API-MMAPI-Monster-Categories]]
> - [[Enable|API-MMAPI-Monster-Enable]]
> - [[ForEachId|API-MMAPI-Monster-ForEachId]]
> - [[GetInternalName|API-MMAPI-Monster-GetInternalName]]
> - [[GetStateId|API-MMAPI-Monster-GetStateId]]
> - [[HasConfig|API-MMAPI-Monster-HasConfig]]
> - [[HasHitPoints|API-MMAPI-Monster-HasHitPoints]]
> - [[HasMonsterId|API-MMAPI-Monster-HasMonsterId]]
> - [[Hooks::AfterDrawMonster|API-MMAPI-Monster-Hooks-AfterDrawMonster]]
> - [[Hooks::BeforeMonsterSpawn|API-MMAPI-Monster-Hooks-BeforeMonsterSpawn]]
> - [[Ids|API-MMAPI-Monster-Ids]]
> - [[IsInState|API-MMAPI-Monster-IsInState]]
> - [[SetDamage|API-MMAPI-Monster-SetDamage]]
> - [[SetHitPoints|API-MMAPI-Monster-SetHitPoints]]
> - [[SpawnMonster|API-MMAPI-Monster-SpawnMonster]]
> - [[SpawnMonsterContext|API-MMAPI-Monster-SpawnMonsterContext]]
> - [[States::Barrel|API-MMAPI-Monster-States-Barrel]]
> - [[States::Bat|API-MMAPI-Monster-States-Bat]]
> - [[States::Cat|API-MMAPI-Monster-States-Cat]]
> - [[States::Clod|API-MMAPI-Monster-States-Clod]]
> - [[States::Enchantern|API-MMAPI-Monster-States-Enchantern]]
> - [[States::Mimic|API-MMAPI-Monster-States-Mimic]]
> - [[States::Mite|API-MMAPI-Monster-States-Mite]]
> - [[States::RockStack|API-MMAPI-Monster-States-RockStack]]
> - [[States::Sap|API-MMAPI-Monster-States-Sap]]
> - [[States::Shroom|API-MMAPI-Monster-States-Shroom]]
> - [[States::Spirit|API-MMAPI-Monster-States-Spirit]]
> - [[States::Statue|API-MMAPI-Monster-States-Statue]]
> - [[States::Tome|API-MMAPI-Monster-States-Tome]]
> - [[TryGetDamage|API-MMAPI-Monster-TryGetDamage]]
> - [[TryGetHitPoints|API-MMAPI-Monster-TryGetHitPoints]]
> - [[TryGetMonsterId|API-MMAPI-Monster-TryGetMonsterId]]
> - [[TryFromInternalName|API-MMAPI-Monster-TryFromInternalName]]
> - [[TryMarkProcessed|API-MMAPI-Monster-TryMarkProcessed]]
>
> </details>

> <details>
> <summary>MMAPI::NPC</summary>
>
> - [[Overview|API-MMAPI-NPC]]
> - [[AfterActivityChangeContext|API-MMAPI-NPC-AfterActivityChangeContext]]
> - [[BeforeActivityChangeContext|API-MMAPI-NPC-BeforeActivityChangeContext]]
> - [[ClearActivityOverride|API-MMAPI-NPC-ClearActivityOverride]]
> - [[Enable|API-MMAPI-NPC-Enable]]
> - [[FindBlipNoiseContext|API-MMAPI-NPC-FindBlipNoiseContext]]
> - [[ForEachId|API-MMAPI-NPC-ForEachId]]
> - [[GetCurrentActivity|API-MMAPI-NPC-GetCurrentActivity]]
> - [[GetData|API-MMAPI-NPC-GetData]]
> - [[GetHeartLevel|API-MMAPI-NPC-GetHeartLevel]]
> - [[GetHeartPoints|API-MMAPI-NPC-GetHeartPoints]]
> - [[GetId|API-MMAPI-NPC-GetId]]
> - [[GetInternalName|API-MMAPI-NPC-GetInternalName]]
> - [[GetLikedGifts|API-MMAPI-NPC-GetLikedGifts]]
> - [[GetLocation|API-MMAPI-NPC-GetLocation]]
> - [[GetLovedGifts|API-MMAPI-NPC-GetLovedGifts]]
> - [[HasActivityOverride|API-MMAPI-NPC-HasActivityOverride]]
> - [[HeartPointsChangedContext|API-MMAPI-NPC-HeartPointsChangedContext]]
> - [[Hooks::AfterActivityChange|API-MMAPI-NPC-Hooks-AfterActivityChange]]
> - [[Hooks::AfterFindBlipNoise|API-MMAPI-NPC-Hooks-AfterFindBlipNoise]]
> - [[Hooks::BeforeActivityChange|API-MMAPI-NPC-Hooks-BeforeActivityChange]]
> - [[Hooks::BeforeHeartPointsChange|API-MMAPI-NPC-Hooks-BeforeHeartPointsChange]]
> - [[Hooks::BeforeReceiveGift|API-MMAPI-NPC-Hooks-BeforeReceiveGift]]
> - [[Ids|API-MMAPI-NPC-Ids]]
> - [[IsAtLocation|API-MMAPI-NPC-IsAtLocation]]
> - [[IsGiftable|API-MMAPI-NPC-IsGiftable]]
> - [[KnowsGiftPreference|API-MMAPI-NPC-KnowsGiftPreference]]
> - [[LearnGiftPreference|API-MMAPI-NPC-LearnGiftPreference]]
> - [[LikesGift|API-MMAPI-NPC-LikesGift]]
> - [[LovesGift|API-MMAPI-NPC-LovesGift]]
> - [[ModifyHeartPoints|API-MMAPI-NPC-ModifyHeartPoints]]
> - [[SetActivityOverride|API-MMAPI-NPC-SetActivityOverride]]
> - [[SetHeartPoints|API-MMAPI-NPC-SetHeartPoints]]
> - [[TryFromInternalName|API-MMAPI-NPC-TryFromInternalName]]
>
> </details>

> <details>
> <summary>MMAPI::Perk</summary>
>
> - [[Overview|API-MMAPI-Perk]]
> - [[Enable|API-MMAPI-Perk-Enable]]
> - [[ForEachId|API-MMAPI-Perk-ForEachId]]
> - [[Ids|API-MMAPI-Perk-Ids]]
> - [[IsActive|API-MMAPI-Perk-IsActive]]
>
> </details>

> <details>
> <summary>MMAPI::Pet</summary>
>
> - [[Overview|API-MMAPI-Pet]]
> - [[Enable|API-MMAPI-Pet-Enable]]
> - [[GetData|API-MMAPI-Pet-GetData]]
> - [[GetHeartPoints|API-MMAPI-Pet-GetHeartPoints]]
> - [[GetJob|API-MMAPI-Pet-GetJob]]
> - [[GetKind|API-MMAPI-Pet-GetKind]]
> - [[GetLocation|API-MMAPI-Pet-GetLocation]]
> - [[GetManagement|API-MMAPI-Pet-GetManagement]]
> - [[GetName|API-MMAPI-Pet-GetName]]
> - [[GetVariant|API-MMAPI-Pet-GetVariant]]
> - [[HasBeenPatToday|API-MMAPI-Pet-HasBeenPatToday]]
> - [[HasEatenToday|API-MMAPI-Pet-HasEatenToday]]
> - [[HeartPointsChangedContext|API-MMAPI-Pet-HeartPointsChangedContext]]
> - [[Hooks::AfterFeed|API-MMAPI-Pet-Hooks-AfterFeed]]
> - [[Hooks::AfterPet|API-MMAPI-Pet-Hooks-AfterPet]]
> - [[Hooks::AfterRoomStart|API-MMAPI-Pet-Hooks-AfterRoomStart]]
> - [[Hooks::BeforeHeartPointsChange|API-MMAPI-Pet-Hooks-BeforeHeartPointsChange]]
> - [[Hooks::OnTimeUpdate|API-MMAPI-Pet-Hooks-OnTimeUpdate]]
> - [[Initializations|API-MMAPI-Pet-Initializations]]
> - [[IsAcquired|API-MMAPI-Pet-IsAcquired]]
> - [[IsBaby|API-MMAPI-Pet-IsBaby]]
> - [[IsHome|API-MMAPI-Pet-IsHome]]
> - [[IsJobActive|API-MMAPI-Pet-IsJobActive]]
> - [[IsKindUnlocked|API-MMAPI-Pet-IsKindUnlocked]]
> - [[Jobs|API-MMAPI-Pet-Jobs]]
> - [[Kinds|API-MMAPI-Pet-Kinds]]
> - [[Managements|API-MMAPI-Pet-Managements]]
> - [[ModifyHeartPoints|API-MMAPI-Pet-ModifyHeartPoints]]
> - [[PettingKinds|API-MMAPI-Pet-PettingKinds]]
> - [[SetHasBeenPatToday|API-MMAPI-Pet-SetHasBeenPatToday]]
> - [[SetHasEatenToday|API-MMAPI-Pet-SetHasEatenToday]]
> - [[SetHeartPoints|API-MMAPI-Pet-SetHeartPoints]]
> - [[SetJob|API-MMAPI-Pet-SetJob]]
> - [[SetManagement|API-MMAPI-Pet-SetManagement]]
>
> </details>

> <details>
> <summary>MMAPI::Player</summary>
>
> - [[Overview|API-MMAPI-Player]]
> - [[AfterHealthChangeContext|API-MMAPI-Player-AfterHealthChangeContext]]
> - [[AfterShouldDieContext|API-MMAPI-Player-AfterShouldDieContext]]
> - [[AfterStaminaChangeContext|API-MMAPI-Player-AfterStaminaChangeContext]]
> - [[AfterUseActionContext|API-MMAPI-Player-AfterUseActionContext]]
> - [[BeforeHealthChangeContext|API-MMAPI-Player-BeforeHealthChangeContext]]
> - [[BeforeManaChangeContext|API-MMAPI-Player-BeforeManaChangeContext]]
> - [[BeforeStaminaChangeContext|API-MMAPI-Player-BeforeStaminaChangeContext]]
> - [[Cardinal|API-MMAPI-Player-Cardinal]]
> - [[CardinalToDegrees|API-MMAPI-Player-CardinalToDegrees]]
> - [[Enable|API-MMAPI-Player-Enable]]
> - [[FaceCardinal|API-MMAPI-Player-FaceCardinal]]
> - [[FaceDir|API-MMAPI-Player-FaceDir]]
> - [[FaceDirContext|API-MMAPI-Player-FaceDirContext]]
> - [[ForEachState|API-MMAPI-Player-ForEachState]]
> - [[ForEachTool|API-MMAPI-Player-ForEachTool]]
> - [[GetEssence|API-MMAPI-Player-GetEssence]]
> - [[GetHealth|API-MMAPI-Player-GetHealth]]
> - [[GetHeldItem|API-MMAPI-Player-GetHeldItem]]
> - [[GetHeldItemId|API-MMAPI-Player-GetHeldItemId]]
> - [[GetInvulnerabilityHits|API-MMAPI-Player-GetInvulnerabilityHits]]
> - [[GetMana|API-MMAPI-Player-GetMana]]
> - [[GetMaxHealth|API-MMAPI-Player-GetMaxHealth]]
> - [[GetMoveSpeed|API-MMAPI-Player-GetMoveSpeed]]
> - [[GetPinnedSpell|API-MMAPI-Player-GetPinnedSpell]]
> - [[GetPosition|API-MMAPI-Player-GetPosition]]
> - [[GetStamina|API-MMAPI-Player-GetStamina]]
> - [[HeldItemContext|API-MMAPI-Player-HeldItemContext]]
> - [[Hooks::AfterHealthChange|API-MMAPI-Player-Hooks-AfterHealthChange]]
> - [[Hooks::AfterHeldItem|API-MMAPI-Player-Hooks-AfterHeldItem]]
> - [[Hooks::AfterMoveSpeed|API-MMAPI-Player-Hooks-AfterMoveSpeed]]
> - [[Hooks::AfterShouldDie|API-MMAPI-Player-Hooks-AfterShouldDie]]
> - [[Hooks::AfterStaminaChange|API-MMAPI-Player-Hooks-AfterStaminaChange]]
> - [[Hooks::AfterToolAction|API-MMAPI-Player-Hooks-AfterToolAction]]
> - [[Hooks::AfterUseActionComplete|API-MMAPI-Player-Hooks-AfterUseActionComplete]]
> - [[Hooks::BeforeChopNode|API-MMAPI-Player-Hooks-BeforeChopNode]]
> - [[Hooks::BeforeFaceDir|API-MMAPI-Player-Hooks-BeforeFaceDir]]
> - [[Hooks::BeforeHealthChange|API-MMAPI-Player-Hooks-BeforeHealthChange]]
> - [[Hooks::BeforeManaChange|API-MMAPI-Player-Hooks-BeforeManaChange]]
> - [[Hooks::BeforePickNode|API-MMAPI-Player-Hooks-BeforePickNode]]
> - [[Hooks::BeforeStaminaChange|API-MMAPI-Player-Hooks-BeforeStaminaChange]]
> - [[Hooks::BeforeToolAction|API-MMAPI-Player-Hooks-BeforeToolAction]]
> - [[IsInState|API-MMAPI-Player-IsInState]]
> - [[ModifyEssence|API-MMAPI-Player-ModifyEssence]]
> - [[ModifyGold|API-MMAPI-Player-ModifyGold]]
> - [[ModifyHealth|API-MMAPI-Player-ModifyHealth]]
> - [[ModifyInvulnerabilityHits|API-MMAPI-Player-ModifyInvulnerabilityHits]]
> - [[ModifyMana|API-MMAPI-Player-ModifyMana]]
> - [[ModifyMaxHealth|API-MMAPI-Player-ModifyMaxHealth]]
> - [[ModifyRenown|API-MMAPI-Player-ModifyRenown]]
> - [[ModifyStamina|API-MMAPI-Player-ModifyStamina]]
> - [[MoveSpeedContext|API-MMAPI-Player-MoveSpeedContext]]
> - [[NodeInteractionContext|API-MMAPI-Player-NodeInteractionContext]]
> - [[Position|API-MMAPI-Player-Position]]
> - [[SetCardinal|API-MMAPI-Player-SetCardinal]]
> - [[SetHealth|API-MMAPI-Player-SetHealth]]
> - [[SetInvulnerabilityHits|API-MMAPI-Player-SetInvulnerabilityHits]]
> - [[SetMaxHealth|API-MMAPI-Player-SetMaxHealth]]
> - [[SetPosition|API-MMAPI-Player-SetPosition]]
> - [[States|API-MMAPI-Player-States]]
> - [[Tool|API-MMAPI-Player-Tool]]
> - [[ToolActionContext|API-MMAPI-Player-ToolActionContext]]
> - [[TryGetState|API-MMAPI-Player-TryGetState]]
>
> </details>

> <details>
> <summary>MMAPI::Skill</summary>
>
> - [[Overview|API-MMAPI-Skill]]
> - [[Enable|API-MMAPI-Skill-Enable]]
> - [[ForEachId|API-MMAPI-Skill-ForEachId]]
> - [[GainExperience|API-MMAPI-Skill-GainExperience]]
> - [[Ids|API-MMAPI-Skill-Ids]]
>
> </details>

> <details>
> <summary>MMAPI::Spell</summary>
>
> - [[Overview|API-MMAPI-Spell]]
> - [[AfterSpellCastContext|API-MMAPI-Spell-AfterSpellCastContext]]
> - [[BeforeSpellCastContext|API-MMAPI-Spell-BeforeSpellCastContext]]
> - [[CanCast|API-MMAPI-Spell-CanCast]]
> - [[CanCastSpellContext|API-MMAPI-Spell-CanCastSpellContext]]
> - [[Cast|API-MMAPI-Spell-Cast]]
> - [[Enable|API-MMAPI-Spell-Enable]]
> - [[ForEachId|API-MMAPI-Spell-ForEachId]]
> - [[GetCost|API-MMAPI-Spell-GetCost]]
> - [[Hooks::AfterCanCastSpell|API-MMAPI-Spell-Hooks-AfterCanCastSpell]]
> - [[Hooks::AfterSpellCast|API-MMAPI-Spell-Hooks-AfterSpellCast]]
> - [[Hooks::BeforeSpellCast|API-MMAPI-Spell-Hooks-BeforeSpellCast]]
> - [[Ids|API-MMAPI-Spell-Ids]]
> - [[SetCost|API-MMAPI-Spell-SetCost]]
>
> </details>

> <details>
> <summary>MMAPI::StatusEffect</summary>
>
> - [[Overview|API-MMAPI-StatusEffect]]
> - [[Cancel|API-MMAPI-StatusEffect-Cancel]]
> - [[CancelAll|API-MMAPI-StatusEffect-CancelAll]]
> - [[CancelStatusEffectContext|API-MMAPI-StatusEffect-CancelStatusEffectContext]]
> - [[Enable|API-MMAPI-StatusEffect-Enable]]
> - [[ForEachId|API-MMAPI-StatusEffect-ForEachId]]
> - [[GetActive|API-MMAPI-StatusEffect-GetActive]]
> - [[Hooks::BeforeCancelStatusEffect|API-MMAPI-StatusEffect-Hooks-BeforeCancelStatusEffect]]
> - [[Hooks::BeforeRegisterStatusEffect|API-MMAPI-StatusEffect-Hooks-BeforeRegisterStatusEffect]]
> - [[Ids|API-MMAPI-StatusEffect-Ids]]
> - [[InfiniteDuration|API-MMAPI-StatusEffect-InfiniteDuration]]
> - [[IsActive|API-MMAPI-StatusEffect-IsActive]]
> - [[RegisterForDuration|API-MMAPI-StatusEffect-RegisterForDuration]]
> - [[RegisterPersistent|API-MMAPI-StatusEffect-RegisterPersistent]]
> - [[RegisterStatusEffectContext|API-MMAPI-StatusEffect-RegisterStatusEffectContext]]
>
> </details>

</details>

<details>
<summary><strong>Items, Crafting, And Objects</strong></summary>

> <details>
> <summary>MMAPI::Archaeology</summary>
>
> - [[Overview|API-MMAPI-Archaeology]]
> - [[AfterChooseRandomArtifactContext|API-MMAPI-Archaeology-AfterChooseRandomArtifactContext]]
> - [[Enable|API-MMAPI-Archaeology-Enable]]
> - [[Hooks::AfterChooseRandomArtifact|API-MMAPI-Archaeology-Hooks-AfterChooseRandomArtifact]]
>
> </details>

> <details>
> <summary>MMAPI::Crafting</summary>
>
> - [[Overview|API-MMAPI-Crafting]]
> - [[AfterCheckItemCraftableContext|API-MMAPI-Crafting-AfterCheckItemCraftableContext]]
> - [[AfterMaximumCraftsContext|API-MMAPI-Crafting-AfterMaximumCraftsContext]]
> - [[BeforePayComponentCostsContext|API-MMAPI-Crafting-BeforePayComponentCostsContext]]
> - [[Context|API-MMAPI-Crafting-Context]]
> - [[Enable|API-MMAPI-Crafting-Enable]]
> - [[ForEachContext|API-MMAPI-Crafting-ForEachContext]]
> - [[Hooks::AfterCheckItemCraftable|API-MMAPI-Crafting-Hooks-AfterCheckItemCraftable]]
> - [[Hooks::AfterMaximumCrafts|API-MMAPI-Crafting-Hooks-AfterMaximumCrafts]]
> - [[Hooks::AfterMenuClose|API-MMAPI-Crafting-Hooks-AfterMenuClose]]
> - [[Hooks::AfterMenuOpen|API-MMAPI-Crafting-Hooks-AfterMenuOpen]]
> - [[Hooks::BeforePayComponentCosts|API-MMAPI-Crafting-Hooks-BeforePayComponentCosts]]
> - [[TryContextFromInternalName|API-MMAPI-Crafting-TryContextFromInternalName]]
> - [[TryGetCurrentContext|API-MMAPI-Crafting-TryGetCurrentContext]]
>
> </details>

> <details>
> <summary>MMAPI::Equipment</summary>
>
> - [[Overview|API-MMAPI-Equipment]]
> - [[Enable|API-MMAPI-Equipment-Enable]]
> - [[EquipmentBonusContext|API-MMAPI-Equipment-EquipmentBonusContext]]
> - [[GetEquippedArmor|API-MMAPI-Equipment-GetEquippedArmor]]
> - [[GetEquippedArmorInfusions|API-MMAPI-Equipment-GetEquippedArmorInfusions]]
> - [[GetEquippedArmorInternalNames|API-MMAPI-Equipment-GetEquippedArmorInternalNames]]
> - [[Hooks::AfterGetEquipmentBonus|API-MMAPI-Equipment-Hooks-AfterGetEquipmentBonus]]
>
> </details>

> <details>
> <summary>MMAPI::Infusion</summary>
>
> - [[Overview|API-MMAPI-Infusion]]
> - [[ForEachId|API-MMAPI-Infusion-ForEachId]]
> - [[GetInternalName|API-MMAPI-Infusion-GetInternalName]]
> - [[Ids|API-MMAPI-Infusion-Ids]]
>
> </details>

> <details>
> <summary>MMAPI::Inventory</summary>
>
> - [[Overview|API-MMAPI-Inventory]]
> - [[AfterSlotDrainContext|API-MMAPI-Inventory-AfterSlotDrainContext]]
> - [[AfterSlotPopContext|API-MMAPI-Inventory-AfterSlotPopContext]]
> - [[CountItem|API-MMAPI-Inventory-CountItem]]
> - [[Enable|API-MMAPI-Inventory-Enable]]
> - [[Hooks::AfterSlotDrain|API-MMAPI-Inventory-Hooks-AfterSlotDrain]]
> - [[Hooks::AfterSlotPop|API-MMAPI-Inventory-Hooks-AfterSlotPop]]
> - [[RemoveItem|API-MMAPI-Inventory-RemoveItem]]
>
> </details>

> <details>
> <summary>MMAPI::Item</summary>
>
> - [[Overview|API-MMAPI-Item]]
> - [[CreateItemPrototypesContext|API-MMAPI-Item-CreateItemPrototypesContext]]
> - [[Drop|API-MMAPI-Item-Drop]]
> - [[DropItemContext|API-MMAPI-Item-DropItemContext]]
> - [[Enable|API-MMAPI-Item-Enable]]
> - [[FindIdsByName|API-MMAPI-Item-FindIdsByName]]
> - [[ForEachItem|API-MMAPI-Item-ForEachItem]]
> - [[GetBinValue|API-MMAPI-Item-GetBinValue]]
> - [[GetDamage|API-MMAPI-Item-GetDamage]]
> - [[GetDisplayDescriptionContext|API-MMAPI-Item-GetDisplayDescriptionContext]]
> - [[GetDisplayNameContext|API-MMAPI-Item-GetDisplayNameContext]]
> - [[GetHealthModifier|API-MMAPI-Item-GetHealthModifier]]
> - [[GetIdFromInternalName|API-MMAPI-Item-GetIdFromInternalName]]
> - [[GetIdsWithTag|API-MMAPI-Item-GetIdsWithTag]]
> - [[GetInternalName|API-MMAPI-Item-GetInternalName]]
> - [[GetItemData|API-MMAPI-Item-GetItemData]]
> - [[GetLocalizationKey|API-MMAPI-Item-GetLocalizationKey]]
> - [[GetLocalizedName|API-MMAPI-Item-GetLocalizedName]]
> - [[GetManaModifier|API-MMAPI-Item-GetManaModifier]]
> - [[GetMaxStack|API-MMAPI-Item-GetMaxStack]]
> - [[GetRenownValue|API-MMAPI-Item-GetRenownValue]]
> - [[GetStaminaModifier|API-MMAPI-Item-GetStaminaModifier]]
> - [[GetStoreValue|API-MMAPI-Item-GetStoreValue]]
> - [[GetTreasureContext|API-MMAPI-Item-GetTreasureContext]]
> - [[GetUiIconContext|API-MMAPI-Item-GetUiIconContext]]
> - [[GiveItemContext|API-MMAPI-Item-GiveItemContext]]
> - [[HasBeenAcquired|API-MMAPI-Item-HasBeenAcquired]]
> - [[HasBeenDonated|API-MMAPI-Item-HasBeenDonated]]
> - [[HasTag|API-MMAPI-Item-HasTag]]
> - [[Hooks::AfterCreateItemPrototypes|API-MMAPI-Item-Hooks-AfterCreateItemPrototypes]]
> - [[Hooks::AfterGetDisplayDescription|API-MMAPI-Item-Hooks-AfterGetDisplayDescription]]
> - [[Hooks::AfterGetDisplayName|API-MMAPI-Item-Hooks-AfterGetDisplayName]]
> - [[Hooks::AfterGetUiIcon|API-MMAPI-Item-Hooks-AfterGetUiIcon]]
> - [[Hooks::BeforeDropItem|API-MMAPI-Item-Hooks-BeforeDropItem]]
> - [[Hooks::BeforeGetTreasure|API-MMAPI-Item-Hooks-BeforeGetTreasure]]
> - [[Hooks::BeforeGiveItem|API-MMAPI-Item-Hooks-BeforeGiveItem]]
> - [[Hooks::BeforeUseItem|API-MMAPI-Item-Hooks-BeforeUseItem]]
> - [[IsDonatable|API-MMAPI-Item-IsDonatable]]
> - [[SetBinValue|API-MMAPI-Item-SetBinValue]]
> - [[SetDamage|API-MMAPI-Item-SetDamage]]
> - [[SetHealthModifier|API-MMAPI-Item-SetHealthModifier]]
> - [[SetManaModifier|API-MMAPI-Item-SetManaModifier]]
> - [[SetStaminaModifier|API-MMAPI-Item-SetStaminaModifier]]
> - [[SetStoreValue|API-MMAPI-Item-SetStoreValue]]
> - [[UseItemContext|API-MMAPI-Item-UseItemContext]]
>
> </details>

> <details>
> <summary>MMAPI::Mail</summary>
>
> - [[Overview|API-MMAPI-Mail]]
> - [[Exists|API-MMAPI-Mail-Exists]]
> - [[SendMail|API-MMAPI-Mail-SendMail]]
>
> </details>

> <details>
> <summary>MMAPI::Object</summary>
>
> - [[Overview|API-MMAPI-Object]]
> - [[BeforeFurniturePlacedContext|API-MMAPI-Object-BeforeFurniturePlacedContext]]
> - [[Enable|API-MMAPI-Object-Enable]]
> - [[FurniturePlacedContext|API-MMAPI-Object-FurniturePlacedContext]]
> - [[GetCategoryId|API-MMAPI-Object-GetCategoryId]]
> - [[GetCategoryIdFromInternalName|API-MMAPI-Object-GetCategoryIdFromInternalName]]
> - [[GetIdFromInternalName|API-MMAPI-Object-GetIdFromInternalName]]
> - [[GetInternalName|API-MMAPI-Object-GetInternalName]]
> - [[GetNode|API-MMAPI-Object-GetNode]]
> - [[GetNodeHitpoints|API-MMAPI-Object-GetNodeHitpoints]]
> - [[GetObjectId|API-MMAPI-Object-GetObjectId]]
> - [[GetPrototype|API-MMAPI-Object-GetPrototype]]
> - [[GetTopLeftPosition|API-MMAPI-Object-GetTopLeftPosition]]
> - [[HasNodeHitpoints|API-MMAPI-Object-HasNodeHitpoints]]
> - [[Hooks::AfterFurniturePlaced|API-MMAPI-Object-Hooks-AfterFurniturePlaced]]
> - [[Hooks::AfterObjectErased|API-MMAPI-Object-Hooks-AfterObjectErased]]
> - [[Hooks::BeforeFurniturePlaced|API-MMAPI-Object-Hooks-BeforeFurniturePlaced]]
> - [[Hooks::BeforeNodeRendererSetSprite|API-MMAPI-Object-Hooks-BeforeNodeRendererSetSprite]]
> - [[InternalNameContains|API-MMAPI-Object-InternalNameContains]]
> - [[IsInternalName|API-MMAPI-Object-IsInternalName]]
> - [[IsLadderCandidate|API-MMAPI-Object-IsLadderCandidate]]
> - [[NodeRendererSetSpriteContext|API-MMAPI-Object-NodeRendererSetSpriteContext]]
> - [[ObjectErasedContext|API-MMAPI-Object-ObjectErasedContext]]
> - [[Position|API-MMAPI-Object-Position]]
> - [[SetNodeHitpoints|API-MMAPI-Object-SetNodeHitpoints]]
>
> </details>

> <details>
> <summary>MMAPI::Recipe</summary>
>
> - [[Overview|API-MMAPI-Recipe]]
> - [[Enable|API-MMAPI-Recipe-Enable]]
> - [[ForEachComponent|API-MMAPI-Recipe-ForEachComponent]]
> - [[GenerateInfusionsContext|API-MMAPI-Recipe-GenerateInfusionsContext]]
> - [[Hooks::AfterGenerateInfusions|API-MMAPI-Recipe-Hooks-AfterGenerateInfusions]]
> - [[IsUnlocked|API-MMAPI-Recipe-IsUnlocked]]
> - [[SetComponentCount|API-MMAPI-Recipe-SetComponentCount]]
> - [[SetComponentDuration|API-MMAPI-Recipe-SetComponentDuration]]
> - [[Unlock|API-MMAPI-Recipe-Unlock]]
>
> </details>

> <details>
> <summary>MMAPI::Renown</summary>
>
> - [[Overview|API-MMAPI-Renown]]
> - [[GetCurrentLevel|API-MMAPI-Renown-GetCurrentLevel]]
> - [[GetLevelCumulativeCost|API-MMAPI-Renown-GetLevelCumulativeCost]]
> - [[GetLevelIndividualCost|API-MMAPI-Renown-GetLevelIndividualCost]]
> - [[GetPoints|API-MMAPI-Renown-GetPoints]]
>
> </details>

</details>

<details>
<summary><strong>UI, Text, And Presentation</strong></summary>

> <details>
> <summary>MMAPI::Bark</summary>
>
> - [[Overview|API-MMAPI-Bark]]
> - [[Emit|API-MMAPI-Bark-Emit]]
> - [[Enable|API-MMAPI-Bark-Enable]]
> - [[ForEachIcon|API-MMAPI-Bark-ForEachIcon]]
> - [[Icons|API-MMAPI-Bark-Icons]]
>
> </details>

> <details>
> <summary>MMAPI::Cosmetic</summary>
>
> - [[Overview|API-MMAPI-Cosmetic]]
> - [[ForEachCosmetic|API-MMAPI-Cosmetic-ForEachCosmetic]]
> - [[IsEquipped|API-MMAPI-Cosmetic-IsEquipped]]
> - [[IsUnlocked|API-MMAPI-Cosmetic-IsUnlocked]]
> - [[Unlock|API-MMAPI-Cosmetic-Unlock]]
>
> </details>

> <details>
> <summary>MMAPI::Cutscene</summary>
>
> - [[Overview|API-MMAPI-Cutscene]]
> - [[Enable|API-MMAPI-Cutscene-Enable]]
> - [[IsRunning|API-MMAPI-Cutscene-IsRunning]]
>
> </details>

> <details>
> <summary>MMAPI::Display</summary>
>
> - [[Overview|API-MMAPI-Display]]
> - [[DisplayResizeContext|API-MMAPI-Display-DisplayResizeContext]]
> - [[Enable|API-MMAPI-Display-Enable]]
> - [[Hooks::AfterDisplayResize|API-MMAPI-Display-Hooks-AfterDisplayResize]]
> - [[Hooks::AfterDrawGui|API-MMAPI-Display-Hooks-AfterDrawGui]]
> - [[Hooks::AfterHudShouldShow|API-MMAPI-Display-Hooks-AfterHudShouldShow]]
> - [[Hooks::BeforePlayHealVfx|API-MMAPI-Display-Hooks-BeforePlayHealVfx]]
> - [[Hooks::BeforeVertigoDrawWithColor|API-MMAPI-Display-Hooks-BeforeVertigoDrawWithColor]]
> - [[HudShouldShowContext|API-MMAPI-Display-HudShouldShowContext]]
> - [[PlayHealVfxContext|API-MMAPI-Display-PlayHealVfxContext]]
> - [[VertigoDrawWithColorContext|API-MMAPI-Display-VertigoDrawWithColorContext]]
>
> </details>

> <details>
> <summary>MMAPI::Gossip</summary>
>
> - [[Overview|API-MMAPI-Gossip]]
> - [[AfterGetSelectionsContext|API-MMAPI-Gossip-AfterGetSelectionsContext]]
> - [[Enable|API-MMAPI-Gossip-Enable]]
> - [[HasGossipedToday|API-MMAPI-Gossip-HasGossipedToday]]
> - [[Hooks::AfterClose|API-MMAPI-Gossip-Hooks-AfterClose]]
> - [[Hooks::AfterGetSelections|API-MMAPI-Gossip-Hooks-AfterGetSelections]]
> - [[SetHasGossipedToday|API-MMAPI-Gossip-SetHasGossipedToday]]
>
> </details>

> <details>
> <summary>MMAPI::Text</summary>
>
> - [[Overview|API-MMAPI-Text]]
> - [[AfterLocalizedStringContext|API-MMAPI-Text-AfterLocalizedStringContext]]
> - [[CloseTextbox|API-MMAPI-Text-CloseTextbox]]
> - [[Enable|API-MMAPI-Text-Enable]]
> - [[GetLocalizedString|API-MMAPI-Text-GetLocalizedString]]
> - [[Hooks::AfterLocalizedString|API-MMAPI-Text-Hooks-AfterLocalizedString]]
> - [[Hooks::BeforeLocalizedString|API-MMAPI-Text-Hooks-BeforeLocalizedString]]
> - [[Hooks::BeforePlayConversation|API-MMAPI-Text-Hooks-BeforePlayConversation]]
> - [[Hooks::BeforePlayText|API-MMAPI-Text-Hooks-BeforePlayText]]
> - [[LocalizedStringContext|API-MMAPI-Text-LocalizedStringContext]]
> - [[PlayConversation|API-MMAPI-Text-PlayConversation]]
> - [[PlayConversationContext|API-MMAPI-Text-PlayConversationContext]]
> - [[PlayTextContext|API-MMAPI-Text-PlayTextContext]]
>
> </details>

> <details>
> <summary>MMAPI::ToolbarMenu</summary>
>
> - [[Overview|API-MMAPI-ToolbarMenu]]
> - [[Enable|API-MMAPI-ToolbarMenu-Enable]]
> - [[ForceUpdate|API-MMAPI-ToolbarMenu-ForceUpdate]]
>
> </details>

> <details>
> <summary>MMAPI::Tutorial</summary>
>
> - [[Overview|API-MMAPI-Tutorial]]
> - [[ForEachId|API-MMAPI-Tutorial-ForEachId]]
> - [[HasSeen|API-MMAPI-Tutorial-HasSeen]]
> - [[Ids|API-MMAPI-Tutorial-Ids]]
> - [[SetSeen|API-MMAPI-Tutorial-SetSeen]]
> - [[Spawn|API-MMAPI-Tutorial-Spawn]]
>
> </details>

> <details>
> <summary>MMAPI::VitalsMenu</summary>
>
> - [[Overview|API-MMAPI-VitalsMenu]]
> - [[Enable|API-MMAPI-VitalsMenu-Enable]]
> - [[SetHealth|API-MMAPI-VitalsMenu-SetHealth]]
> - [[SetMaxHealth|API-MMAPI-VitalsMenu-SetMaxHealth]]
>
> </details>

</details>

<details>
<summary><strong>World Objects And Encounters</strong></summary>

> <details>
> <summary>MMAPI::Bug</summary>
>
> - [[Overview|API-MMAPI-Bug]]
> - [[BugSpawnContext|API-MMAPI-Bug-BugSpawnContext]]
> - [[Enable|API-MMAPI-Bug-Enable]]
> - [[Hooks::AfterBugSpawn|API-MMAPI-Bug-Hooks-AfterBugSpawn]]
> - [[Spawn|API-MMAPI-Bug-Spawn]]
> - [[SpawnCustom|API-MMAPI-Bug-SpawnCustom]]
>
> </details>

> <details>
> <summary>MMAPI::Fish</summary>
>
> - [[Overview|API-MMAPI-Fish]]
> - [[Enable|API-MMAPI-Fish-Enable]]
> - [[HasLoot|API-MMAPI-Fish-HasLoot]]
> - [[Hooks::AfterDiveCelebration|API-MMAPI-Fish-Hooks-AfterDiveCelebration]]
> - [[Hooks::AfterFishCelebration|API-MMAPI-Fish-Hooks-AfterFishCelebration]]
> - [[TryGetItemId|API-MMAPI-Fish-TryGetItemId]]
> - [[TryGetLoot|API-MMAPI-Fish-TryGetLoot]]
> - [[TryMarkProcessed|API-MMAPI-Fish-TryMarkProcessed]]
>
> </details>

> <details>
> <summary>MMAPI::Instance</summary>
>
> - [[Overview|API-MMAPI-Instance]]
> - [[AttemptInteractContext|API-MMAPI-Instance-AttemptInteractContext]]
> - [[Enable|API-MMAPI-Instance-Enable]]
> - [[Hooks::BeforeAttemptInteract|API-MMAPI-Instance-Hooks-BeforeAttemptInteract]]
> - [[Hooks::BeforeInteract|API-MMAPI-Instance-Hooks-BeforeInteract]]
> - [[Hooks::OnObjectCall|API-MMAPI-Instance-Hooks-OnObjectCall]]
> - [[InteractContext|API-MMAPI-Instance-InteractContext]]
> - [[IsNamed|API-MMAPI-Instance-IsNamed]]
> - [[Objects|API-MMAPI-Instance-Objects]]
>
> </details>

</details>

<details>
<summary><strong>Input And Low-Level Helpers</strong></summary>

> <details>
> <summary>MMAPI::Engine</summary>
>
> - [[Overview|API-MMAPI-Engine]]
> - [[AssetGetIndex|API-MMAPI-Engine-AssetGetIndex]]
> - [[AssetType|API-MMAPI-Engine-AssetType]]
> - [[AudioIsPlaying|API-MMAPI-Engine-AudioIsPlaying]]
> - [[DrawRectangle|API-MMAPI-Engine-DrawRectangle]]
> - [[DrawSetColor|API-MMAPI-Engine-DrawSetColor]]
> - [[DrawSprite|API-MMAPI-Engine-DrawSprite]]
> - [[GetMouseX|API-MMAPI-Engine-GetMouseX]]
> - [[GetMouseY|API-MMAPI-Engine-GetMouseY]]
> - [[GetWindowHeight|API-MMAPI-Engine-GetWindowHeight]]
> - [[GetWindowWidth|API-MMAPI-Engine-GetWindowWidth]]
> - [[GlobalVariableExists|API-MMAPI-Engine-GlobalVariableExists]]
> - [[GlobalVariableGet|API-MMAPI-Engine-GlobalVariableGet]]
> - [[GlobalVariableSet|API-MMAPI-Engine-GlobalVariableSet]]
> - [[InstanceCreateLayer|API-MMAPI-Engine-InstanceCreateLayer]]
> - [[InstanceVariableGet|API-MMAPI-Engine-InstanceVariableGet]]
> - [[InstanceVariableSet|API-MMAPI-Engine-InstanceVariableSet]]
> - [[IsNumeric|API-MMAPI-Engine-IsNumeric]]
> - [[IsObject|API-MMAPI-Engine-IsObject]]
> - [[LayerExists|API-MMAPI-Engine-LayerExists]]
> - [[PlaySoundEffect|API-MMAPI-Engine-PlaySoundEffect]]
> - [[StopSoundEffect|API-MMAPI-Engine-StopSoundEffect]]
> - [[StructVariableExists|API-MMAPI-Engine-StructVariableExists]]
> - [[StructVariableGet|API-MMAPI-Engine-StructVariableGet]]
> - [[StructVariableRemove|API-MMAPI-Engine-StructVariableRemove]]
> - [[StructVariableSet|API-MMAPI-Engine-StructVariableSet]]
> - [[WindowHasFocus|API-MMAPI-Engine-WindowHasFocus]]
>
> </details>

> <details>
> <summary>MMAPI::Input</summary>
>
> - [[Overview|API-MMAPI-Input]]
> - [[Actions|API-MMAPI-Input-Actions]]
> - [[CheckValueContext|API-MMAPI-Input-CheckValueContext]]
> - [[Enable|API-MMAPI-Input-Enable]]
> - [[GamepadButtons|API-MMAPI-Input-GamepadButtons]]
> - [[Hooks::AfterTakePress|API-MMAPI-Input-Hooks-AfterTakePress]]
> - [[Hooks::BeforeCheckValue|API-MMAPI-Input-Hooks-BeforeCheckValue]]
> - [[IsKeybindDown|API-MMAPI-Input-IsKeybindDown]]
> - [[IsKeybindPressed|API-MMAPI-Input-IsKeybindPressed]]
> - [[Keybind|API-MMAPI-Input-Keybind]]
> - [[Keybind::TryToString|API-MMAPI-Input-Keybind-TryToString]]
> - [[KeyboardKeys|API-MMAPI-Input-KeyboardKeys]]
> - [[TakePressContext|API-MMAPI-Input-TakePressContext]]
> - [[TryParseKeybind|API-MMAPI-Input-TryParseKeybind]]
>
> </details>

> <details>
> <summary>MMAPI::Math</summary>
>
> - [[Overview|API-MMAPI-Math]]
> - [[GetDistance|API-MMAPI-Math-GetDistance]]
>
> </details>

> <details>
> <summary>MMAPI::T2</summary>
>
> - [[Overview|API-MMAPI-T2]]
> - [[Enable|API-MMAPI-T2-Enable]]
> - [[HasWorldFact|API-MMAPI-T2-HasWorldFact]]
> - [[Read|API-MMAPI-T2-Read]]
> - [[ReadAllWorldFacts|API-MMAPI-T2-ReadAllWorldFacts]]
> - [[ReadWorldFact|API-MMAPI-T2-ReadWorldFact]]
>
> </details>

</details>

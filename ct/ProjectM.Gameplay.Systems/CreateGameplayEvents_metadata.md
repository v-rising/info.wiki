Type: ProjectM.Gameplay.Systems.CreateGameplayEvents:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.CreateGameplayEvents/Countered
		ProjectM.Gameplay.Systems.CreateGameplayEvents/<>c__DisplayClass11_0
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnHit
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_TriggerCounterOnGameplayEvent
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventCounterTrigger
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventShieldTrigger
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateGameplayEventOnInventoryChange
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDeath
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnDamageTaken
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityUse
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityCast
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityPostCast
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateEventOnAbilityInterrupt
		ProjectM.Gameplay.Systems.CreateGameplayEvents/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob12

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CreateGameplayEventsOnDamageTakenQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>CreateEventOnHit_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>CreateEventOnHit_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>TriggerDirectionalShieldOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>TriggerDirectionalShieldOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>TriggerCounterOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>TriggerCounterOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>CreateEventCounterTrigger_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>CreateEventCounterTrigger_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>CreateEventShieldTrigger_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>CreateEventShieldTrigger_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>CreateGameplayEventOnInventoryChange_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>CreateGameplayEventOnInventoryChange_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>CreateEventOnDeath_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>CreateEventOnDeath_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>CreateEventOnDamageTaken_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x130
		Has Default: False

	Field: <>CreateEventOnDamageTaken_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x140
		Has Default: False

	Field: <>CreateEventOnAbilityUse_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <>CreateEventOnAbilityUse_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x158
		Has Default: False

	Field: <>CreateEventOnAbilityCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Field: <>CreateEventOnAbilityCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x170
		Has Default: False

	Field: <>CreateEventOnAbilityPostCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x178
		Has Default: False

	Field: <>CreateEventOnAbilityPostCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x188
		Has Default: False

	Field: <>CreateEventOnAbilityInterrupt_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x190
		Has Default: False

	Field: <>CreateEventOnAbilityInterrupt_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: <>OnUpdate_LambdaJob12_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: <>OnUpdate_LambdaJob12_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1B8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0294B360
		Ram Offset 0x18294c560
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0294B550
		Ram Offset 0x18294c750
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0294B5E0
		Ram Offset 0x18294c7e0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02949A60
		Ram Offset 0x18294ac60
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateEventOnHit_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294DD30
		Ram Offset 0x18294ef30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTriggerDirectionalShieldOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294E4A0
		Ram Offset 0x18294f6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTriggerCounterOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294E310
		Ram Offset 0x18294f510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventCounterTrigger_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294D360
		Ram Offset 0x18294e560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventShieldTrigger_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294DE90
		Ram Offset 0x18294f090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateGameplayEventOnInventoryChange_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294E020
		Ram Offset 0x18294f220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnDeath_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294DBD0
		Ram Offset 0x18294edd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnDamageTaken_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294DA70
		Ram Offset 0x18294ec70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityUse_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294D910
		Ram Offset 0x18294eb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294D4F0
		Ram Offset 0x18294e6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityPostCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294D7B0
		Ram Offset 0x18294e9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityInterrupt_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294D650
		Ram Offset 0x18294e850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob12_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0294E1B0
		Ram Offset 0x18294f3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateEventOnHit_RunWithoutJobSystem_00001256$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02949880
		Ram Offset 0x18294aa80
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent_RunWithoutJobSystem_0000125F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02949A10
		Ram Offset 0x18294ac10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TriggerCounterOnGameplayEvent_RunWithoutJobSystem_00001268$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029499C0
		Ram Offset 0x18294abc0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventCounterTrigger_RunWithoutJobSystem_00001271$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029496A0
		Ram Offset 0x18294a8a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventShieldTrigger_RunWithoutJobSystem_0000127A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029498D0
		Ram Offset 0x18294aad0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateGameplayEventOnInventoryChange_RunWithoutJobSystem_00001283$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02949920
		Ram Offset 0x18294ab20
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnDeath_RunWithoutJobSystem_0000128C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02949830
		Ram Offset 0x18294aa30
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityUse_RunWithoutJobSystem_0000129E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029497E0
		Ram Offset 0x18294a9e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityCast_RunWithoutJobSystem_000012A7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029496F0
		Ram Offset 0x18294a8f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityPostCast_RunWithoutJobSystem_000012B0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02949790
		Ram Offset 0x18294a990
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityInterrupt_RunWithoutJobSystem_000012B9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02949740
		Ram Offset 0x18294a940
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob12_RunWithoutJobSystem_000012C2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02949970
		Ram Offset 0x18294ab70
		Virtual Method Slot: 65535

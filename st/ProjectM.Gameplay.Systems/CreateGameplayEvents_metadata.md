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
		File Offset 0x010E94C0
		Ram Offset 0x1810ea0c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E96B0
		Ram Offset 0x1810ea2b0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010E9740
		Ram Offset 0x1810ea340
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x010E7BC0
		Ram Offset 0x1810e87c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCreateEventOnHit_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EBE90
		Ram Offset 0x1810eca90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTriggerDirectionalShieldOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EC600
		Ram Offset 0x1810ed200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTriggerCounterOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EC470
		Ram Offset 0x1810ed070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventCounterTrigger_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EB4C0
		Ram Offset 0x1810ec0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventShieldTrigger_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EBFF0
		Ram Offset 0x1810ecbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateGameplayEventOnInventoryChange_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EC180
		Ram Offset 0x1810ecd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnDeath_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EBD30
		Ram Offset 0x1810ec930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnDamageTaken_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EBBD0
		Ram Offset 0x1810ec7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityUse_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EBA70
		Ram Offset 0x1810ec670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EB650
		Ram Offset 0x1810ec250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityPostCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EB910
		Ram Offset 0x1810ec510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCreateEventOnAbilityInterrupt_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EB7B0
		Ram Offset 0x1810ec3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob12_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x010EC310
		Ram Offset 0x1810ecf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CreateEventOnHit_RunWithoutJobSystem_00001256$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E79E0
		Ram Offset 0x1810e85e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TriggerDirectionalShieldOnGameplayEvent_RunWithoutJobSystem_0000125F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7B70
		Ram Offset 0x1810e8770
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_TriggerCounterOnGameplayEvent_RunWithoutJobSystem_00001268$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7B20
		Ram Offset 0x1810e8720
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventCounterTrigger_RunWithoutJobSystem_00001271$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7800
		Ram Offset 0x1810e8400
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventShieldTrigger_RunWithoutJobSystem_0000127A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7A30
		Ram Offset 0x1810e8630
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateGameplayEventOnInventoryChange_RunWithoutJobSystem_00001283$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7A80
		Ram Offset 0x1810e8680
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnDeath_RunWithoutJobSystem_0000128C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7990
		Ram Offset 0x1810e8590
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityUse_RunWithoutJobSystem_0000129E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7940
		Ram Offset 0x1810e8540
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityCast_RunWithoutJobSystem_000012A7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7850
		Ram Offset 0x1810e8450
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityPostCast_RunWithoutJobSystem_000012B0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E78F0
		Ram Offset 0x1810e84f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateEventOnAbilityInterrupt_RunWithoutJobSystem_000012B9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E78A0
		Ram Offset 0x1810e84a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob12_RunWithoutJobSystem_000012C2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x010E7AD0
		Ram Offset 0x1810e86d0
		Virtual Method Slot: 65535

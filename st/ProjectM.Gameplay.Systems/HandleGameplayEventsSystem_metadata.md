Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/InstantiateAbilityForCharacter
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_1
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_2
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_3
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ReflectProjectileOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeAbilityOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeEnergyOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DealDamageOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ForceCastOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_HealOwnerOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlaySequenceOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropFromTablesOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayImpactOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyBuffOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveBuffOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnPrefabOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TransformBuffTargetOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ApplyKnockbackOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DestroyOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_GenerateAggroOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_SpawnMinionOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ChangeBloodOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_ConsumeItemOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropItemOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RunScriptOnGameplayEvent
		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_RemoveOnHitTrigger

	Field: _HealthChangeBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrierSystem
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _GameplayEventsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ServerScriptMapper
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _VBloodSystem
		Type: ProjectM.VBloodSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _TilePolygons
		Type: ProjectM.Tiles.TileMapCollisionMath/TilePolygons
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _OutOfCombatStringHash
		Type: System.Int32
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _MinionComponentsToRemove
		Type: Unity.Entities.ComponentTypes
		Offset in Defining Type: 0x11C
		Has Default: False

	Field: <>DebugGameplayEvents_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x168
		Has Default: False

	Field: <>DebugGameplayEvents_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x178
		Has Default: False

	Field: <>ReflectProjectileOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x180
		Has Default: False

	Field: <>ReflectProjectileOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x190
		Has Default: False

	Field: <>ChangeAbilityOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x198
		Has Default: False

	Field: <>ChangeAbilityOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: <>ChangeEnergyOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: <>ChangeEnergyOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: <>DealDamageOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: <>DealDamageOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: <>ForceCastOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: <>ForceCastOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: <>OnUpdate_LambdaJob6_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x208
		Has Default: False

	Field: <>HealOwnerOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x210
		Has Default: False

	Field: <>HealOwnerOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x220
		Has Default: False

	Field: <>PlaySequenceOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x228
		Has Default: False

	Field: <>PlaySequenceOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x238
		Has Default: False

	Field: <>DropFromTablesOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x240
		Has Default: False

	Field: <>DropFromTablesOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x250
		Has Default: False

	Field: <>PlayImpactOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x258
		Has Default: False

	Field: <>PlayImpactOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x268
		Has Default: False

	Field: <>PlayBlinkSequenceOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x270
		Has Default: False

	Field: <>PlayBlinkSequenceOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x280
		Has Default: False

	Field: <>ApplyBuffOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x288
		Has Default: False

	Field: <>ApplyBuffOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x298
		Has Default: False

	Field: <>RemoveBuffOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: <>RemoveBuffOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2B0
		Has Default: False

	Field: <>SpawnPrefabOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2B8
		Has Default: False

	Field: <>SpawnPrefabOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2C8
		Has Default: False

	Field: <>TransformBuffTargetOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2D0
		Has Default: False

	Field: <>TransformBuffTargetOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: <>ApplyKnockbackOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: <>ApplyKnockbackOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x2F8
		Has Default: False

	Field: <>DestroyOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x300
		Has Default: False

	Field: <>DestroyOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x310
		Has Default: False

	Field: <>GenerateAggroOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x318
		Has Default: False

	Field: <>GenerateAggroOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x328
		Has Default: False

	Field: <>OnUpdate_LambdaJob19_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x330
		Has Default: False

	Field: <>OnUpdate_LambdaJob19_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x340
		Has Default: False

	Field: <>SpawnMinionOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x348
		Has Default: False

	Field: <>SpawnMinionOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x358
		Has Default: False

	Field: <>ChangeBloodOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x360
		Has Default: False

	Field: <>ChangeBloodOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x370
		Has Default: False

	Field: <>ConsumeItemOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x378
		Has Default: False

	Field: <>ConsumeItemOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x388
		Has Default: False

	Field: <>DropItemOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x390
		Has Default: False

	Field: <>DropItemOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x3A0
		Has Default: False

	Field: <>RunScriptOnGameplayEvent_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x3A8
		Has Default: False

	Field: <>RunScriptOnGameplayEvent_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x3B8
		Has Default: False

	Field: <>RemoveOnHitTrigger_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x3C0
		Has Default: False

	Field: <>RemoveOnHitTrigger_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x3D0
		Has Default: False

	Field: _SingletonEntityQuery_RelicDropped_21
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x3D8
		Has Default: False

	Field: _SingletonEntityQuery_ServerGameBalanceSettings_22
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x3E8
		Has Default: False

	Field: _SingletonEntityQuery_KnockbackAssetsSingleton_23
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x3F8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008E1430
		Ram Offset 0x1808e2030
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008E1A60
		Ram Offset 0x1808e2660
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x008E1B30
		Ram Offset 0x1808e2730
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
		File Offset 0x008DE0D0
		Ram Offset 0x1808decd0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDebugGameplayEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E63E0
		Ram Offset 0x1808e6fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForReflectProjectileOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7670
		Ram Offset 0x1808e8270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeAbilityOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E5C10
		Ram Offset 0x1808e6810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeEnergyOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E5F30
		Ram Offset 0x1808e6b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDealDamageOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6250
		Ram Offset 0x1808e6e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForForceCastOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6A20
		Ram Offset 0x1808e7620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob6_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7030
		Ram Offset 0x1808e7c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHealOwnerOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6D40
		Ram Offset 0x1808e7940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPlaySequenceOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E74E0
		Ram Offset 0x1808e80e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDropFromTablesOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6700
		Ram Offset 0x1808e7300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPlayImpactOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7350
		Ram Offset 0x1808e7f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPlayBlinkSequenceOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E71C0
		Ram Offset 0x1808e7dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplyBuffOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E58F0
		Ram Offset 0x1808e64f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveBuffOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7800
		Ram Offset 0x1808e8400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnPrefabOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7DE0
		Ram Offset 0x1808e89e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTransformBuffTargetOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7F70
		Ram Offset 0x1808e8b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplyKnockbackOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E5A80
		Ram Offset 0x1808e6680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDestroyOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6570
		Ram Offset 0x1808e7170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGenerateAggroOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6BB0
		Ram Offset 0x1808e77b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob19_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6ED0
		Ram Offset 0x1808e7ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnMinionOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7C50
		Ram Offset 0x1808e8850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeBloodOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E5DA0
		Ram Offset 0x1808e69a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForConsumeItemOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E60C0
		Ram Offset 0x1808e6cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDropItemOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E6890
		Ram Offset 0x1808e7490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRunScriptOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7AF0
		Ram Offset 0x1808e86f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveOnHitTrigger_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x008E7990
		Ram Offset 0x1808e8590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ReflectProjectileOnGameplayEvent_RunWithoutJobSystem_00001313$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDF40
		Ram Offset 0x1808deb40
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ChangeAbilityOnGameplayEvent_RunWithoutJobSystem_0000131C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDB30
		Ram Offset 0x1808de730
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ChangeEnergyOnGameplayEvent_RunWithoutJobSystem_00001325$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDB80
		Ram Offset 0x1808de780
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DealDamageOnGameplayEvent_RunWithoutJobSystem_0000132E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDBD0
		Ram Offset 0x1808de7d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ForceCastOnGameplayEvent_RunWithoutJobSystem_00001337$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDCC0
		Ram Offset 0x1808de8c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob6_RunWithoutJobSystem_00001340$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDE00
		Ram Offset 0x1808dea00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HealOwnerOnGameplayEvent_RunWithoutJobSystem_00001349$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDD60
		Ram Offset 0x1808de960
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PlaySequenceOnGameplayEvent_RunWithoutJobSystem_00001352$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDEF0
		Ram Offset 0x1808deaf0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DropFromTablesOnGameplayEvent_RunWithoutJobSystem_0000135B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDC70
		Ram Offset 0x1808de870
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PlayImpactOnGameplayEvent_RunWithoutJobSystem_00001364$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDEA0
		Ram Offset 0x1808deaa0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent_RunWithoutJobSystem_0000136D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDE50
		Ram Offset 0x1808dea50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplyBuffOnGameplayEvent_RunWithoutJobSystem_00001376$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDA90
		Ram Offset 0x1808de690
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveBuffOnGameplayEvent_RunWithoutJobSystem_0000137F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDF90
		Ram Offset 0x1808deb90
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnPrefabOnGameplayEvent_RunWithoutJobSystem_00001388$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DE080
		Ram Offset 0x1808dec80
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplyKnockbackOnGameplayEvent_RunWithoutJobSystem_0000139A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDAE0
		Ram Offset 0x1808de6e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DestroyOnGameplayEvent_RunWithoutJobSystem_000013A3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDC20
		Ram Offset 0x1808de820
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GenerateAggroOnGameplayEvent_RunWithoutJobSystem_000013AC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDD10
		Ram Offset 0x1808de910
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob19_RunWithoutJobSystem_000013B3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDDB0
		Ram Offset 0x1808de9b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnMinionOnGameplayEvent_RunWithoutJobSystem_000013BC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DE030
		Ram Offset 0x1808dec30
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveOnHitTrigger_RunWithoutJobSystem_000013E7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x008DDFE0
		Ram Offset 0x1808debe0
		Virtual Method Slot: 65535

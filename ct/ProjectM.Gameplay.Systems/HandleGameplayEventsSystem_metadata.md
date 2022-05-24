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
		File Offset 0x01F8CDF0
		Ram Offset 0x181f8dff0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F8D420
		Ram Offset 0x181f8e620
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01F8D4F0
		Ram Offset 0x181f8e6f0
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
		File Offset 0x01F89A90
		Ram Offset 0x181f8ac90
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDebugGameplayEvents_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F91DA0
		Ram Offset 0x181f92fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForReflectProjectileOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F93030
		Ram Offset 0x181f94230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeAbilityOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F915D0
		Ram Offset 0x181f927d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeEnergyOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F918F0
		Ram Offset 0x181f92af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDealDamageOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F91C10
		Ram Offset 0x181f92e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForForceCastOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F923E0
		Ram Offset 0x181f935e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob6_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F929F0
		Ram Offset 0x181f93bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHealOwnerOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F92700
		Ram Offset 0x181f93900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPlaySequenceOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F92EA0
		Ram Offset 0x181f940a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDropFromTablesOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F920C0
		Ram Offset 0x181f932c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPlayImpactOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F92D10
		Ram Offset 0x181f93f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForPlayBlinkSequenceOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F92B80
		Ram Offset 0x181f93d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplyBuffOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F912B0
		Ram Offset 0x181f924b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveBuffOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F931C0
		Ram Offset 0x181f943c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnPrefabOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F937A0
		Ram Offset 0x181f949a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForTransformBuffTargetOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F93930
		Ram Offset 0x181f94b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForApplyKnockbackOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F91440
		Ram Offset 0x181f92640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDestroyOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F91F30
		Ram Offset 0x181f93130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGenerateAggroOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F92570
		Ram Offset 0x181f93770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob19_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F92890
		Ram Offset 0x181f93a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnMinionOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F93610
		Ram Offset 0x181f94810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForChangeBloodOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F91760
		Ram Offset 0x181f92960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForConsumeItemOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F91A80
		Ram Offset 0x181f92c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForDropItemOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F92250
		Ram Offset 0x181f93450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRunScriptOnGameplayEvent_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F934B0
		Ram Offset 0x181f946b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemoveOnHitTrigger_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01F93350
		Ram Offset 0x181f94550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ReflectProjectileOnGameplayEvent_RunWithoutJobSystem_00001313$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89900
		Ram Offset 0x181f8ab00
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ChangeAbilityOnGameplayEvent_RunWithoutJobSystem_0000131C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F894F0
		Ram Offset 0x181f8a6f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ChangeEnergyOnGameplayEvent_RunWithoutJobSystem_00001325$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89540
		Ram Offset 0x181f8a740
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DealDamageOnGameplayEvent_RunWithoutJobSystem_0000132E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89590
		Ram Offset 0x181f8a790
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ForceCastOnGameplayEvent_RunWithoutJobSystem_00001337$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89680
		Ram Offset 0x181f8a880
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob6_RunWithoutJobSystem_00001340$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F897C0
		Ram Offset 0x181f8a9c0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_HealOwnerOnGameplayEvent_RunWithoutJobSystem_00001349$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89720
		Ram Offset 0x181f8a920
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PlaySequenceOnGameplayEvent_RunWithoutJobSystem_00001352$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F898B0
		Ram Offset 0x181f8aab0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DropFromTablesOnGameplayEvent_RunWithoutJobSystem_0000135B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89630
		Ram Offset 0x181f8a830
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PlayImpactOnGameplayEvent_RunWithoutJobSystem_00001364$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89860
		Ram Offset 0x181f8aa60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_PlayBlinkSequenceOnGameplayEvent_RunWithoutJobSystem_0000136D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89810
		Ram Offset 0x181f8aa10
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplyBuffOnGameplayEvent_RunWithoutJobSystem_00001376$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89450
		Ram Offset 0x181f8a650
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveBuffOnGameplayEvent_RunWithoutJobSystem_0000137F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89950
		Ram Offset 0x181f8ab50
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnPrefabOnGameplayEvent_RunWithoutJobSystem_00001388$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89A40
		Ram Offset 0x181f8ac40
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_ApplyKnockbackOnGameplayEvent_RunWithoutJobSystem_0000139A$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F894A0
		Ram Offset 0x181f8a6a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DestroyOnGameplayEvent_RunWithoutJobSystem_000013A3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F895E0
		Ram Offset 0x181f8a7e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GenerateAggroOnGameplayEvent_RunWithoutJobSystem_000013AC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F896D0
		Ram Offset 0x181f8a8d0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob19_RunWithoutJobSystem_000013B3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F89770
		Ram Offset 0x181f8a970
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnMinionOnGameplayEvent_RunWithoutJobSystem_000013BC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F899F0
		Ram Offset 0x181f8abf0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemoveOnHitTrigger_RunWithoutJobSystem_000013E7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F899A0
		Ram Offset 0x181f8aba0
		Virtual Method Slot: 65535

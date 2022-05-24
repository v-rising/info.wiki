Type: ProjectM.Gameplay.Systems.OnDeathSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.OnDeathSystem/DropInventoryJob
		ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass16_0
		ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass22_0
		ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass23_0
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ServerBalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _YieldXPOnDeathEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _YieldEssenceOnDeathEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PlaySequenceOnDeathEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CreateDropTableItemsOnDeathEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _DropInventoryOnDeathEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _CastleWallsEntities
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>CreateDropTableItemsJob_DropOnDeath_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>DropInventoryJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _SingletonEntityQuery_RelicDropped_26
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CDA060
		Ram Offset 0x180cdac60
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CDA340
		Ram Offset 0x180cdaf40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CDA3F0
		Ram Offset 0x180cdaff0
		Virtual Method Slot: 13

	Method: SetCastleHeathSiege:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CDAD80
		Ram Offset 0x180cdb980
		Virtual Method Slot: 65535

	Method: AnnounceCastleBreaches:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CD89D0
		Ram Offset 0x180cd95d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 1:
			Name: postUpdateCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: YieldXPOnDeath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CDB6B0
		Ram Offset 0x180cdc2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
	Method: YieldEssenceOnDeath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CDB220
		Ram Offset 0x180cdbe20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: sctPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: modifier
			Type: System.Single
			Default Value: 
	Method: PlaySequenceOnDeath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CDA9F0
		Ram Offset 0x180cdb5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: CreateDropTableItemsOnDeath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CD8E70
		Ram Offset 0x180cd9a70
		Virtual Method Slot: 65535

	Method: DropInventoryOnDeath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CD9240
		Ram Offset 0x180cd9e40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00CD9C30
		Ram Offset 0x180cda830
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00CDB0C0
		Ram Offset 0x180cdbcc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000157B$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CD9BE0
		Ram Offset 0x180cda7e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath_RunWithoutJobSystem_00001583$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CD9B40
		Ram Offset 0x180cda740
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_DropInventoryJob_RunWithoutJobSystem_00001589$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CD9B90
		Ram Offset 0x180cda790
		Virtual Method Slot: 65535

Type: ProjectM.UseConsumableSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UseConsumableSystem/<>c__DisplayClass17_0
		ProjectM.UseConsumableSystem/<>c__DisplayClass18_0
		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_FindExistingBuff
		ProjectM.UseConsumableSystem/ProjectM.<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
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

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>FindExistingBuff_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>FindExistingBuff_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>GiveProgressionOnConsume_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02906560
		Ram Offset 0x182907760
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02906900
		Ram Offset 0x182907b00
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x029069C0
		Ram Offset 0x182907bc0
		Virtual Method Slot: 13

	Method: UseItem:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: useItem
			Type: ProjectM.Network.UseItemEvent
			Default Value: 
		Parameter 2:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 3:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 4:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 5:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 6:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 7:
			Name: sctPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: sctCollection
			Type: ProjectM.SCTTypeCollection
			Default Value: 
	Method: ApplyBuffOnConsume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02905370
		Ram Offset 0x182906570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: shouldConsumeItem
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 5:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: GiveProgressionOnConsume:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02905CC0
		Ram Offset 0x182906ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventoryItem
			Type: ProjectM.InventoryBuffer
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: shouldConsumeItem
			Type: System.Boolean
			Default Value: 
	Method: CastAbility:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02905760
		Ram Offset 0x182906960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventoryItem
			Type: ProjectM.InventoryBuffer
			Default Value: 
		Parameter 1:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 2:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: itemEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: removeByItemEntity
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: shouldConsumeItem
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02906230
		Ram Offset 0x182907430
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFindExistingBuff_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02907D50
		Ram Offset 0x182908f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FindExistingBuff_RunWithoutJobSystem_00000E9C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02906190
		Ram Offset 0x182907390
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_GiveProgressionOnConsume_LambdaJob0_RunWithoutJobSystem_00000EA4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029061E0
		Ram Offset 0x1829073e0
		Virtual Method Slot: 65535

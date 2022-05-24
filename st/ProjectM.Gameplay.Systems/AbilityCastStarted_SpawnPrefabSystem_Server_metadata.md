Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/<>c__DisplayClass5_0
		ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DestroyBarrier
		Type: ProjectM.DestroyBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x012194C0
		Ram Offset 0x18121a0c0
		Virtual Method Slot: 5

	Method: TryRemoveBuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01219870
		Ram Offset 0x18121a470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ability
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01219590
		Ram Offset 0x18121a190
		Virtual Method Slot: 13

	Method: TrySpawnPrefabOnCast:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01219AC0
		Ram Offset 0x18121a6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 3:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: getSpawnPrefabOnCast
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnStartCast>
			Default Value: 
		Parameter 5:
			Name: getBuffComponentFuncs
			Type: ProjectM.BuffUtility/GetBuffComponentsFuncs
			Default Value: 
		Parameter 6:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: ignoreInCombatBuff
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x012192C0
		Ram Offset 0x181219ec0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0121A1A0
		Ram Offset 0x18121ada0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
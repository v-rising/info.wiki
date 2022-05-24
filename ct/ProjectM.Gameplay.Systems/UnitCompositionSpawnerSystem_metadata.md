Type: ProjectM.UnitCompositionSpawnerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DayNightCycle
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ReplaceAIQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>ResetSpawnersIfOutsideTimeSpan_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>ResetSpawnersIfOutsideTimeSpan_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>RemapAndTriggerRespawnForMissingUnits_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>RemapAndTriggerRespawnForMissingUnits_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>SpawnUnits_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: <>SpawnUnits_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>SetWasDisabled_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>SetWasDisabled_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x128
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A4CA0
		Ram Offset 0x1822a5ea0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A4F40
		Ram Offset 0x1822a6140
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022A4F90
		Ram Offset 0x1822a6190
		Virtual Method Slot: 13

	Method: GetRandomSpawnDelay:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x022A4590
		Ram Offset 0x1822a5790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 1:
			Name: dayNightCycle
			Type: ProjectM.DayNightCycle
			Default Value: 
		Parameter 2:
			Name: compositionSpawn
			Type: ProjectM.UnitCompositionSpawner
			Default Value: 
	Method: TrySpawnUnit:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x022A5950
		Ram Offset 0x1822a6b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unitPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: newPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: newRotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 3:
			Name: guard
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 5:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 6:
			Name: newEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: getPlacementJobParams
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
			Default Value: 
		Parameter 8:
			Name: getAiGameplayData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscAiGameplayData>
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
		File Offset 0x022A47E0
		Ram Offset 0x1822a59e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForResetSpawnersIfOutsideTimeSpan_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022A61E0
		Ram Offset 0x1822a73e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForRemapAndTriggerRespawnForMissingUnits_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022A5FA0
		Ram Offset 0x1822a71a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSpawnUnits_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022A6510
		Ram Offset 0x1822a7710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetWasDisabled_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022A63B0
		Ram Offset 0x1822a75b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan_RunWithoutJobSystem_00000AB8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A46F0
		Ram Offset 0x1822a58f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits_RunWithoutJobSystem_00000AC1$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A46A0
		Ram Offset 0x1822a58a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnUnits_RunWithoutJobSystem_00000ACA$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A4790
		Ram Offset 0x1822a5990
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SetWasDisabled_RunWithoutJobSystem_00000AD3$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A4740
		Ram Offset 0x1822a5940
		Virtual Method Slot: 65535

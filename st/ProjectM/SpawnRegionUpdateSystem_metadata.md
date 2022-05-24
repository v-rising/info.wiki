Type: ProjectM.SpawnRegionUpdateSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.SpawnRegionUpdateSystem/QueuedSpawnRequest
		ProjectM.SpawnRegionUpdateSystem/UpdateJob
		ProjectM.SpawnRegionUpdateSystem/<>c__DisplayClass16_0
		ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_UpdateSpawnRegions
		ProjectM.SpawnRegionUpdateSystem/ProjectM.<>c__DisplayClass_PrioritizeSpawnRequestsAndDisposeEvents

	Static Field: MinimumRespawnAttemptDelay
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

	Static Field: MaximumRespawnAttemptDelay
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 40

	Static Field: PenaltySecondsPerFailedSpawn
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.5

	Static Field: MaxSpawnAttemptsPerFrame
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 24

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _EventPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _QueuedSpawnRequests
		Type: Unity.Collections.NativeList`1<ProjectM.SpawnRegionUpdateSystem/QueuedSpawnRequest>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _PlacementProfilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _ReplaceAIQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _DetachAIQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>UpdateSpawnRegions_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E9420
		Ram Offset 0x1847ea020
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E97D0
		Ram Offset 0x1847ea3d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x047E9840
		Ram Offset 0x1847ea440
		Virtual Method Slot: 13

	Method: ScheduleUpdateSpawnRegions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x047E9D00
		Ram Offset 0x1847ea900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnECB
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: serverTime
			Type: ProjectM.ServerTime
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
		File Offset 0x047E93F0
		Ram Offset 0x1847e9ff0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateSpawnRegions_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x047EA270
		Ram Offset 0x1847eae70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
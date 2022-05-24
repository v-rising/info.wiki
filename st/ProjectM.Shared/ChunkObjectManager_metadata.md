Type: ProjectM.Terrain.ChunkObjectManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ChunkObjectManager/NewChunkObjectOwnerToProcess
		ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass16_0
		ProjectM.Terrain.ChunkObjectManager/<>c__DisplayClass17_0
		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build
		ProjectM.Terrain.ChunkObjectManager/ProjectM.Terrain.<>c__DisplayClass_SpawnObjects_LambdaJob0

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ChunkWaypoints
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.ChunkWaypointData>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ChunkPortals
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _NetherSpawnPositions
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _NewChunkObjectOwners
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.ChunkObjectManager/NewChunkObjectOwnerToProcess>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _RequiredQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: CollectionJobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>FindNewChunkObjectOwnersJob_Build_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>FindNewChunkObjectOwnersJob_Build_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>SpawnObjects_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _SingletonEntityQuery_ServerRuntimeSettings_5
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: GetChunkWaypointsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, ProjectM.Terrain.ChunkWaypointData>
		File Offset 0x00FC0120
		Ram Offset 0x180fc0d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetChunkPortalsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>>
		File Offset 0x00FC0100
		Ram Offset 0x180fc0d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetNetherSpawnPositionsAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData>
		File Offset 0x00FC0140
		Ram Offset 0x180fc0d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FC0850
		Ram Offset 0x180fc1450
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FC0C40
		Ram Offset 0x180fc1840
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FC0CD0
		Ram Offset 0x180fc18d0
		Virtual Method Slot: 13

	Method: FindNewLoadedChunkObjectOwners_Build:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FBFF90
		Ram Offset 0x180fc0b90
		Virtual Method Slot: 65535

	Method: SpawnObjects:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FC0EE0
		Ram Offset 0x180fc1ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: serverWasLoaded
			Type: System.Boolean
			Default Value: 
	Method: InstantiateChunkObject:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00FC0200
		Ram Offset 0x180fc0e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 2:
			Name: staticTransformIndex
			Type: ProjectM.StaticTransformIndex
			Default Value: 
		Parameter 3:
			Name: chunkTransform
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 4:
			Name: chunkObjectTRS
			Type: Unity.Mathematics.float4x4
			Default Value: 
		Parameter 5:
			Name: prefab
			Type: Unity.Entities.Entity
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
		File Offset 0x00FC04E0
		Ram Offset 0x180fc10e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFindNewChunkObjectOwnersJob_Build_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00FC1170
		Ram Offset 0x180fc1d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_FindNewChunkObjectOwnersJob_Build_RunWithoutJobSystem_00000F44$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC0160
		Ram Offset 0x180fc0d60
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_SpawnObjects_LambdaJob0_RunWithoutJobSystem_00000F4C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FC01B0
		Ram Offset 0x180fc0db0
		Virtual Method Slot: 65535

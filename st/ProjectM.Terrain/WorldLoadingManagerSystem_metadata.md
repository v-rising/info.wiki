Type: ProjectM.Terrain.WorldLoadingManagerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoadingData
		ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoader
		ProjectM.Terrain.WorldLoadingManagerSystem/ChunkPortalLink
		ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass16_0
		ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass17_0
		ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass18_0
		ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass19_0
		ProjectM.Terrain.WorldLoadingManagerSystem/<>c__DisplayClass20_0
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_CalculateChunksToSpawn
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TravelBuff
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindTravellingEntities_TeleportBuff
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindPlayerPositions
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindSpawnPositions
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunks
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_IdentifyLoadedChunks
		ProjectM.Terrain.WorldLoadingManagerSystem/ProjectM.Terrain.<>c__DisplayClass_FindChunkPortals

	Static Field: ChunkLoaderLoadingArea
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 50

	Static Field: MaxClientLoadedChunkCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Field: _Travellers
		Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Mathematics.float3>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LoadedChunks
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _NonLoadedChunks
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoadingData>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ChunkLoaders
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoader>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _AdjacentChunks
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ChunkPortals
		Type: Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkPortalLink>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _SceneSystem
		Type: Unity.Scenes.SceneSystem
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _IsServer
		Type: System.Boolean
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>CalculateChunksToSpawn_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>FindTravellingEntities_TravelBuff_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>FindTravellingEntities_TravelBuff_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>FindTravellingEntities_TeleportBuff_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>FindTravellingEntities_TeleportBuff_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>FindPlayerPositions_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>FindPlayerPositions_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>FindSpawnPositions_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>FindSpawnPositions_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>FindChunks_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>FindChunks_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x108
		Has Default: False

	Field: <>IdentifyLoadedChunks_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>IdentifyLoadedChunks_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x120
		Has Default: False

	Field: <>FindChunkPortals_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x128
		Has Default: False

	Field: <>FindChunkPortals_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_8
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _SingletonEntityQuery_CameraTarget_9
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011F5C10
		Ram Offset 0x1811f6810
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011F5E40
		Ram Offset 0x1811f6a40
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011F5F10
		Ram Offset 0x1811f6b10
		Virtual Method Slot: 13

	Method: FindTravellingPlayers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011F45D0
		Ram Offset 0x1811f51d0
		Virtual Method Slot: 65535

	Method: FindChunkLoaders:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011F36C0
		Ram Offset 0x1811f42c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkLoaders
			Type: Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoader>
			Default Value: 
		Parameter 1:
			Name: travellers
			Type: Unity.Collections.NativeHashMap`2<Unity.Entities.Entity, Unity.Mathematics.float3>
			Default Value: 
		Parameter 2:
			Name: translations
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 3:
			Name: teams
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team>
			Default Value: 
	Method: FindNonLoadedChunks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011F42B0
		Ram Offset 0x1811f4eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadedChunks
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: nonLoadedChunks
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, ProjectM.Terrain.WorldLoadingManagerSystem/ChunkLoadingData>
			Default Value: 
	Method: FindChunkPortals:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011F4120
		Ram Offset 0x1811f4d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkPortals
			Type: Unity.Collections.NativeList`1<ProjectM.Terrain.WorldLoadingManagerSystem/ChunkPortalLink>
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
		File Offset 0x011F4B90
		Ram Offset 0x1811f5790
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFindTravellingEntities_TravelBuff_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011F6FE0
		Ram Offset 0x1811f7be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindTravellingEntities_TeleportBuff_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011F6E50
		Ram Offset 0x1811f7a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindPlayerPositions_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011F6B30
		Ram Offset 0x1811f7730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindSpawnPositions_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011F6CC0
		Ram Offset 0x1811f78c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindChunks_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011F69A0
		Ram Offset 0x1811f75a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForIdentifyLoadedChunks_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011F7170
		Ram Offset 0x1811f7d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForFindChunkPortals_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x011F6810
		Ram Offset 0x1811f7410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CalculateChunksToSpawn_RunWithoutJobSystem_000003D0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F4910
		Ram Offset 0x1811f5510
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindTravellingEntities_TravelBuff_RunWithoutJobSystem_000003D7$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F4AF0
		Ram Offset 0x1811f56f0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindTravellingEntities_TeleportBuff_RunWithoutJobSystem_000003E0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F4AA0
		Ram Offset 0x1811f56a0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindPlayerPositions_RunWithoutJobSystem_000003E9$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F4A00
		Ram Offset 0x1811f5600
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindSpawnPositions_RunWithoutJobSystem_000003F2$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F4A50
		Ram Offset 0x1811f5650
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindChunks_RunWithoutJobSystem_000003FB$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F49B0
		Ram Offset 0x1811f55b0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_IdentifyLoadedChunks_RunWithoutJobSystem_00000404$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F4B40
		Ram Offset 0x1811f5740
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindChunkPortals_RunWithoutJobSystem_0000040D$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011F4960
		Ram Offset 0x1811f5560
		Virtual Method Slot: 65535

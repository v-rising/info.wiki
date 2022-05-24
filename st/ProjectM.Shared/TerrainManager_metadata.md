Type: ProjectM.Terrain.TerrainManager:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Terrain.TerrainManager/AdditionalSceneData
		ProjectM.Terrain.TerrainManager/ProcessedMetadataTag
		ProjectM.Terrain.TerrainManager/LoadedMetadataTag
		ProjectM.Terrain.TerrainManager/StartedLoadingTag
		ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk
		ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene
		ProjectM.Terrain.TerrainManager/RegisterNewTerrainsJob
		ProjectM.Terrain.TerrainManager/UnregisterDeletedTerrainsJob
		ProjectM.Terrain.TerrainManager/UnregisterDeletedLoadRequestsJob
		ProjectM.Terrain.TerrainManager/RegisterNewMetadatasJob
		ProjectM.Terrain.TerrainManager/RegisterNewAdditionalChunksJob
		ProjectM.Terrain.TerrainManager/UnregisterDeletedAdditionalChunksJob

	Field: _InputJobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ChunkMetadataLoadedEventPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ChunkLoadedEventPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _EventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ChunkMetadatasToInitializeQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _NewLoadedMetadataQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _NewTerrainChunksQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _UnloadedTerrainChunksQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _NewAdditionalScenesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _UnregisteredAdditionalScenesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SceneSystem
		Type: Unity.Scenes.SceneSystem
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _GameDataInitializedSingleton
		Type: SingletonAccessor`1<ProjectM.GameDataInitializedSingleton>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _RuntimeSettingsSingleton
		Type: SingletonAccessor`1<ProjectM.ServerRuntimeSettings>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _RegisteredAdditionalScenes
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId,ProjectM.Terrain.TerrainManager/AdditionalSceneData>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _LoadedTerrainChunkSceneEntities
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId,Unity.Entities.Entity>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _LoadedTerrainChunkEntities
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId,Unity.Entities.Entity>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _TerrainChunkMetadatas
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _SubSceneMetadataEntities
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.SubSceneGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _ChunkDatabaseInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _WaitingForChunksToLoadOnStartupCount
		Type: System.Int32
		Offset in Defining Type: 0x124
		Has Default: False

	Field: _IsServer
		Type: System.Boolean
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _TerrainChunksJobHandle
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _WaitingForChunksToLoadOnStartup
		Type: Unity.Collections.NativeHashSet`1<ProjectM.Terrain.TerrainChunk>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: InitializeTerrainFlags
		Type: ProjectM.Terrain.InitializeTerrainFlags
		Offset in Defining Type: 0x150
		Has Default: False

	Method: get_IsWorldInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C80020
		Ram Offset 0x181c80c20
		Virtual Method Slot: 65535

	Method: get_ChunkDatabaseInitialized:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01546480
		Ram Offset 0x181547080
		Virtual Method Slot: 65535

	Method: get_WaitingForChunksToLoadOnStartupCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x011DCC70
		Ram Offset 0x1811dd870
		Virtual Method Slot: 65535

	Method: GetChunksAndComplete:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunkLookup
		File Offset 0x01C7D600
		Ram Offset 0x181c7e200
		Virtual Method Slot: 65535

	Method: GetChunksAsync:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunkLookup
		File Offset 0x01C7D640
		Ram Offset 0x181c7e240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddInputJobHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB1F10
		Ram Offset 0x180fb2b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: GetChunkMetadatas:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, Unity.Entities.Entity>
		File Offset 0x011D2F20
		Ram Offset 0x1811d3b20
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01C7E310
		Ram Offset 0x181c7ef10
		Virtual Method Slot: 5

	Method: UnloadChunk:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C7FFA0
		Ram Offset 0x181c80ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: TryUnloadChunkScene:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C7FEA0
		Ram Offset 0x181c80aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkSceneId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01C7ED20
		Ram Offset 0x181c7f920
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01C7EE40
		Ram Offset 0x181c7fa40
		Virtual Method Slot: 13

	Method: HandleAdditionalScenes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C7D770
		Ram Offset 0x181c7e370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
	Method: IsCoordinateLoadingActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7E090
		Ram Offset 0x181c7ec90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: InitializeMetadatas:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C7DB90
		Ram Offset 0x181c7e790
		Virtual Method Slot: 65535

	Method: GetOrLoadSceneMetadataEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01C7D660
		Ram Offset 0x181c7e260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loadIfMissing
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: subSceneGUID
			Type: ProjectM.Terrain.SubSceneGUID
			Default Value: 
		Parameter 2:
			Name: startedLoading
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: loadPriority
			Type: System.Int32
			Default Value: 1
	Method: TryLoadChunk:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01C7F600
		Ram Offset 0x181c80200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: loadSynchronously
			Type: System.Boolean
			Default Value: False
	Method: TryLoadAdditionalScene:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C7F350
		Ram Offset 0x181c7ff50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
	Method: TryLoadScene:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x01C7F9E0
		Ram Offset 0x181c805e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: request
			Type: ProjectM.Terrain.LoadTerrainChunkRequest
			Default Value: 
		Parameter 1:
			Name: trimPersistentData
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: startedLoadingMetadata
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: loadSynchronously
			Type: System.Boolean
			Default Value: False
	Method: LoadChunkCustom:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x01C7E110
		Ram Offset 0x181c7ed10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sceneSystem
			Type: Unity.Scenes.SceneSystem
			Default Value: 
		Parameter 1:
			Name: loadTerrainChunkRequest
			Type: ProjectM.Terrain.LoadTerrainChunkRequest
			Default Value: 
		Parameter 2:
			Name: loadToTargetWorld
			Type: ProjectM.LoadToTargetWorld
			Default Value: 
		Parameter 3:
			Name: customFlags
			Type: Unity.Entities.SceneLoadFlags
			Default Value: 0
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4

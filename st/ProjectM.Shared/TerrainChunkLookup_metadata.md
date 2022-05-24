Type: ProjectM.Terrain.TerrainChunkLookup:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: LoadedTerrainChunksEntities
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId,Unity.Entities.Entity>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainChunkLookup
		File Offset 0x007047B0
		Ram Offset 0x1807053b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunks
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId, Unity.Entities.Entity>
			Default Value: 
	Method: TryGetCoreChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7AD50
		Ram Offset 0x181c7b950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: terrainChunkEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsCoreChunkLoaded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7AC70
		Ram Offset 0x181c7b870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: TryGetChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C7ACE0
		Ram Offset 0x181c7b8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkSceneId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
		Parameter 1:
			Name: terrainChunkEntity
			Type: Unity.Entities.Entity
			Default Value: 
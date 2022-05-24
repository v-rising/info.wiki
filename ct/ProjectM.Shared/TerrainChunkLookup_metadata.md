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
		File Offset 0x00D0EBC0
		Ram Offset 0x180d0fdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: terrainChunks
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId, Unity.Entities.Entity>
			Default Value: 
	Method: TryGetCoreChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03703F40
		Ram Offset 0x183705140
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
		File Offset 0x03703E60
		Ram Offset 0x183705060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coordinate
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
	Method: TryGetChunk:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03703ED0
		Ram Offset 0x1837050d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkSceneId
			Type: ProjectM.Terrain.ChunkSceneId
			Default Value: 
		Parameter 1:
			Name: terrainChunkEntity
			Type: Unity.Entities.Entity
			Default Value: 
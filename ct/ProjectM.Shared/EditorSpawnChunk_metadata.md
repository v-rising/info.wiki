Type: ProjectM.Terrain.EditorSpawnChunk:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: ChunkCoordinate
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ChunkGuid
		Type: ProjectM.Terrain.SubSceneGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ChunkHasSpawnPoints
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

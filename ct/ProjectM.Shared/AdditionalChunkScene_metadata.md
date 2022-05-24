Type: ProjectM.Terrain.AdditionalChunkScene:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: ChunkCoordinate
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SceneType
		Type: ProjectM.Terrain.ChunkSceneType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SubSceneGUID
		Type: ProjectM.Terrain.SubSceneGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Rotation
		Type: ProjectM.Terrain.OrthogonalRotation
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Spawned
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

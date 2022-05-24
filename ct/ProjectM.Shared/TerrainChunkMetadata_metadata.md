Type: ProjectM.Terrain.TerrainChunkMetadata:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Coordinate
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SubSceneGUID
		Type: ProjectM.Terrain.SubSceneGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Rotation
		Type: ProjectM.Terrain.OrthogonalRotation
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WorldZone
		Type: ProjectM.Terrain.WorldZone
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: SceneType
		Type: ProjectM.Terrain.ChunkSceneType
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ChunkName
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x22
		Has Default: False

	Field: HasChunkPortals
		Type: System.Boolean
		Offset in Defining Type: 0xA2
		Has Default: False

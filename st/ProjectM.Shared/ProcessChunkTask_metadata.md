Type: ProjectM.Terrain.ProcessChunkTask:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: WorldTransformationMatrix
		Type: Unity.Mathematics.float4x4
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LocalTransformationMatrix
		Type: Unity.Mathematics.float4x4
		Offset in Defining Type: 0x40
		Has Default: False

	Field: TerrainChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ChunkWorldBounds
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x88
		Has Default: False

	Field: TerrainEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ChunkRotation
		Type: ProjectM.Terrain.OrthogonalRotation
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: WorldTarget
		Type: ProjectM.WorldType
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: ChunkId
		Type: ProjectM.Terrain.ChunkSceneId
		Offset in Defining Type: 0xA8
		Has Default: False

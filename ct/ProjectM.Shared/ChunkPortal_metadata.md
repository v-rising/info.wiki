Type: ProjectM.ChunkPortal:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: FromChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FromChunkPortalIndex
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ToChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ToChunkPortalIndex
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: InPositionOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x18
		Has Default: False

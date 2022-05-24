Type: ProjectM.Terrain.ChunkPortalData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: PortalEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PortalPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x8
		Has Default: False

	Field: PortalRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x14
		Has Default: False

	Field: ToChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ToChunkPortalIndex
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: InPositionOffset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x30
		Has Default: False

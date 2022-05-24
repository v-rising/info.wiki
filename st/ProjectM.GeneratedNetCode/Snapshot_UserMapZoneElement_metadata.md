Type: ProjectM.Network.Snapshot_UserMapZoneElement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: IsChunkInstance
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: UserZoneEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ZoneStartChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ZoneType
		Type: ProjectM.Terrain.WorldZone
		Offset in Defining Type: 0x14
		Has Default: False

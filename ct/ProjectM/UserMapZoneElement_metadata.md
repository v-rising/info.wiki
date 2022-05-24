Type: ProjectM.UserMapZoneElement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: ZoneType
		Type: ProjectM.Terrain.WorldZone
		Offset in Defining Type: 0x0
		Has Default: False

	Field: IsChunkInstance
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ZoneStartChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x8
		Has Default: False

	Field: UserZoneEntity
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x10
		Has Default: False

	Method: IsWorldZone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x026DA550
		Ram Offset 0x1826db750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneId
			Type: ProjectM.Terrain.WorldZoneId
			Default Value: 
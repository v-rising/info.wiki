Type: ProjectM.Terrain.WorldZoneId:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.Terrain.WorldZoneId>

	Field: ZoneType
		Type: ProjectM.Terrain.WorldZone
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ZoneStartChunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x4
		Has Default: False

	Field: IsChunkInstance
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02B29E60
		Ram Offset 0x182b2b060
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.WorldZoneId
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02B29ED0
		Ram Offset 0x182b2b0d0
		Virtual Method Slot: 3

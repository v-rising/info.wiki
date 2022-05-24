Type: ProjectM.Terrain.MapZoneId:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.MapZoneId>

	Field: ChunkCoordinate
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ZoneIndex
		Type: System.Byte
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBA370
		Ram Offset 0x180dbaf70
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBA3D0
		Ram Offset 0x180dbafd0
		Virtual Method Slot: 2

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBA310
		Ram Offset 0x180dbaf10
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBA410
		Ram Offset 0x180dbb010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DBA370
		Ram Offset 0x180dbaf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: obj1
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
		Parameter 1:
			Name: obj2
			Type: ProjectM.Terrain.MapZoneId
			Default Value: 
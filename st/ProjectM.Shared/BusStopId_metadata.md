Type: ProjectM.Terrain.BusStopId:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<ProjectM.Terrain.BusStopId>

	Field: Chunk
		Type: ProjectM.Terrain.TerrainChunk
		Offset in Defining Type: 0x0
		Has Default: False

	Field: BusStopGuid
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FBA000
		Ram Offset 0x180fbac00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: busStopGuid
			Type: ProjectM.AssetGuid
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB9F40
		Ram Offset 0x180fbab40
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.BusStopId
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FB9EE0
		Ram Offset 0x180fbaae0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FB9FC0
		Ram Offset 0x180fbabc0
		Virtual Method Slot: 2

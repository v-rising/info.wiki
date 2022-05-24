Type: ProjectM.Terrain.WorldRoadGraph:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Nested Types:
		ProjectM.Terrain.WorldRoadGraph/BusStopData

	Field: IsCreated
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Blob
		Type: Unity.Entities.BlobAssetReference`1<ProjectM.Terrain.WorldRoadGraphBlob>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BusStops
		Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027EA580
		Ram Offset 0x1827eb780
		Virtual Method Slot: 4

	Method: TryGetBusStopPosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027EA5E0
		Ram Offset 0x1827eb7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldRoadGraph
			Type: ProjectM.Terrain.WorldRoadGraph
			Default Value: 
		Parameter 1:
			Name: busStopId
			Type: ProjectM.Terrain.BusStopId
			Default Value: 
		Parameter 2:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: TryGetBusStop:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027EA6D0
		Ram Offset 0x1827eb8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldRoadGraph
			Type: ProjectM.Terrain.WorldRoadGraph
			Default Value: 
		Parameter 1:
			Name: busStopId
			Type: ProjectM.Terrain.BusStopId
			Default Value: 
		Parameter 2:
			Name: busStopData
			Type: ProjectM.Terrain.WorldRoadGraph/BusStopData
			Default Value: 
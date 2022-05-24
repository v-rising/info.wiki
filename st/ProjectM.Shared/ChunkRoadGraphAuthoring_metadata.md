Type: ProjectM.Terrain.ChunkRoadGraphAuthoring:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetRoadTypeSettings:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<System.Byte, ProjectM.Terrain.RoadTypeSettings>
		File Offset 0x013BBE40
		Ram Offset 0x1813bca40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serializedGraph
			Type: ProjectM.Terrain.SerializedChunkRoadGraph
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: ConvertBlobAsset:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkRoadGraph
		File Offset 0x013BB7F0
		Ram Offset 0x1813bc3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serializedGraph
			Type: ProjectM.Terrain.SerializedChunkRoadGraph
			Default Value: 
		Parameter 1:
			Name: tempAllocator
			Type: Unity.Collections.Allocator
			Default Value: 
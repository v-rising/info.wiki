Type: ProjectM.Terrain.ChunkRoadGraphAuthoring:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetRoadTypeSettings:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<System.Byte, ProjectM.Terrain.RoadTypeSettings>
		File Offset 0x02D1CB10
		Ram Offset 0x182d1dd10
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
		File Offset 0x02D1C4C0
		Ram Offset 0x182d1d6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serializedGraph
			Type: ProjectM.Terrain.SerializedChunkRoadGraph
			Default Value: 
		Parameter 1:
			Name: tempAllocator
			Type: Unity.Collections.Allocator
			Default Value: 
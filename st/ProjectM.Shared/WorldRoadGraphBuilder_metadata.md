Type: ProjectM.Terrain.WorldRoadGraphBuilder:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Terrain.WorldRoadGraphBuilder/ChunkRoadGraphInput
		ProjectM.Terrain.WorldRoadGraphBuilder/BuilderData_Node
		ProjectM.Terrain.WorldRoadGraphBuilder/BuilderData_BusStop
		ProjectM.Terrain.WorldRoadGraphBuilder/BuilderData_EdgeNode
		ProjectM.Terrain.WorldRoadGraphBuilder/BuilderData
		ProjectM.Terrain.WorldRoadGraphBuilder/EdgeNodeKey

	Method: BuildWorldRoadGraph:
		Accessibility: Public
		Return Type: ProjectM.Terrain.WorldRoadGraph
		File Offset 0x00FECDB0
		Ram Offset 0x180fed9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkGraphs
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldRoadGraphBuilder/ChunkRoadGraphInput>
			Default Value: 
		Parameter 1:
			Name: tempAllocator
			Type: Unity.Collections.Allocator
			Default Value: 
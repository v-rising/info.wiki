Type: ProjectM.Terrain.RoadPathfinding:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Terrain.RoadPathfinding/SolverResult
		ProjectM.Terrain.RoadPathfinding/Node
		ProjectM.Terrain.RoadPathfinding/NodeData
		ProjectM.Terrain.RoadPathfinding/SolveJobData

	Method: TryFindPath:
		Accessibility: Public
		Return Type: ProjectM.Terrain.RoadPathfinding/SolverResult
		File Offset 0x01214170
		Ram Offset 0x181214d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldRoadGraph
			Type: ProjectM.Terrain.WorldRoadGraph
			Default Value: 
		Parameter 1:
			Name: from
			Type: ProjectM.Terrain.BusStopId
			Default Value: 
		Parameter 2:
			Name: to
			Type: ProjectM.Terrain.BusStopId
			Default Value: 
		Parameter 3:
			Name: roadTypePreferrence
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.RoadTypePathfindingWeightsElement>
			Default Value: 
		Parameter 4:
			Name: resultPath
			Type: Unity.Collections.NativeList`1<Unity.Mathematics.float3>
			Default Value: 
	Method: TryFindPath:
		Accessibility: Public
		Return Type: ProjectM.Terrain.RoadPathfinding/SolverResult
		File Offset 0x01214360
		Ram Offset 0x181214f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldRoadGraph
			Type: ProjectM.Terrain.WorldRoadGraph
			Default Value: 
		Parameter 1:
			Name: fromNodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: toNodeIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: roadTypeWeights
			Type: Unity.Collections.NativeArray`1<ProjectM.Terrain.RoadTypePathfindingWeightsElement>
			Default Value: 
		Parameter 4:
			Name: resultPath
			Type: Unity.Collections.NativeList`1<Unity.Mathematics.float3>
			Default Value: 
	Method: CalculateHeuristic:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x012140C0
		Ram Offset 0x181214cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: EuclidianH:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x012140C0
		Ram Offset 0x181214cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Visit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01214AA0
		Ram Offset 0x1812156a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: next
			Type: ProjectM.Terrain.WorldRoadGraphBlob/Neighbour
			Default Value: 
		Parameter 1:
			Name: open
			Type: ProjectM.NativeMinHeap`1<ProjectM.Terrain.RoadPathfinding/Node>
			Default Value: 
		Parameter 2:
			Name: openData
			Type: Unity.Collections.NativeHashMap`2<System.Int32, ProjectM.Terrain.RoadPathfinding/NodeData>
			Default Value: 
		Parameter 3:
			Name: closed
			Type: Unity.Collections.NativeHashSet`1<System.Int32>
			Default Value: 
		Parameter 4:
			Name: current
			Type: ProjectM.Terrain.RoadPathfinding/Node
			Default Value: 
		Parameter 5:
			Name: end
			Type: ProjectM.Terrain.RoadPathfinding/Node
			Default Value: 
		Parameter 6:
			Name: jobData
			Type: ProjectM.Terrain.RoadPathfinding/SolveJobData
			Default Value: 
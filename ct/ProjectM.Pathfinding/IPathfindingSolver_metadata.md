Type: ProjectM.Pathfinding.IPathfindingSolver:
	Base Class: 
		

	Interfaces:

	Method: Solve:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathfindingSolverResult
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 0

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: terrain
			Type: ProjectM.Pathfinding.PathfindingTerrain
			Default Value: 
		Parameter 2:
			Name: agentTerrainData
			Type: ProjectM.Pathfinding.TerrainData
			Default Value: 
		Parameter 3:
			Name: pathBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer>
			Default Value: 
		Parameter 4:
			Name: maxExpansions
			Type: System.Int32
			Default Value: 
	Method: CalculateHeuristic:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 1

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.int2
			Default Value: 
Type: ProjectM.Pathfinding.AvoidPathfindingSolver:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Pathfinding.IPathfindingSolver

	Field: Target
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetDistance
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Solve:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathfindingSolverResult
		File Offset 0x052CA770
		Ram Offset 0x1852cb970
		Virtual Method Slot: 4

		Parameter 0:
			Name: startPos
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
		File Offset 0x052CA710
		Ram Offset 0x1852cb910
		Virtual Method Slot: 5

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.int2
			Default Value: 
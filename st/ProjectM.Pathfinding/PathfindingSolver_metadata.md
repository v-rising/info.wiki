Type: ProjectM.Pathfinding.PathfindingSolver:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Mode
		Type: ProjectM.Pathfinding.PathfindingMode
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ApproachSolver
		Type: ProjectM.Pathfinding.ApproachPathfindingSolver
		Offset in Defining Type: 0x4
		Has Default: False

	Field: AvoidSolver
		Type: ProjectM.Pathfinding.AvoidPathfindingSolver
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Solve:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathfindingSolverResult
		File Offset 0x03BB79E0
		Ram Offset 0x183bb85e0
		Virtual Method Slot: 65535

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
	Method: Approach:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathfindingSolver
		File Offset 0x03BB7970
		Ram Offset 0x183bb8570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: Avoid:
		Accessibility: Public
		Return Type: ProjectM.Pathfinding.PathfindingSolver
		File Offset 0x03BB79A0
		Ram Offset 0x183bb85a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: targetDistance
			Type: System.Single
			Default Value: 
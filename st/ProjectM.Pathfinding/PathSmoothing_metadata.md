Type: ProjectM.Pathfinding.PathSmoothing:
	Base Class: 
		System.Object

	Interfaces:

	Method: Smooth:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03BB6D10
		Ram Offset 0x183bb7910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pathBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer>
			Default Value: 
		Parameter 1:
			Name: pathfindingTerrain
			Type: ProjectM.Pathfinding.PathfindingTerrain
			Default Value: 
		Parameter 2:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: LineOfSight:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03BB64D0
		Ram Offset 0x183bb70d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: pathfindingTerrain
			Type: ProjectM.Pathfinding.PathfindingTerrain
			Default Value: 
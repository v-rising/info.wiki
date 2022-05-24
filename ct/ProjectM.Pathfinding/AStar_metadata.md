Type: ProjectM.Pathfinding.AStar:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Pathfinding.AStar/Node
		ProjectM.Pathfinding.AStar/VisitConstants`1
		ProjectM.Pathfinding.AStar/NodeData

	Method: Visit:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02752CE0
		Ram Offset 0x182753ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: open
			Type: ProjectM.NativeMinHeap`1<ProjectM.Pathfinding.AStar/Node>
			Default Value: 
		Parameter 2:
			Name: openData
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.Pathfinding.AStar/NodeData>
			Default Value: 
		Parameter 3:
			Name: closed
			Type: Unity.Collections.NativeHashSet`1<Unity.Mathematics.int2>
			Default Value: 
		Parameter 4:
			Name: current
			Type: ProjectM.Pathfinding.AStar/Node
			Default Value: 
		Parameter 5:
			Name: end
			Type: ProjectM.Pathfinding.AStar/Node
			Default Value: 
		Parameter 6:
			Name: data
			Type: ProjectM.Pathfinding.AStar/VisitConstants`1<T>
			Default Value: 
		Parameter 7:
			Name: requirement
			Type: System.Single
			Default Value: 
	Method: ReconstructPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x052C9A90
		Ram Offset 0x1852cac90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeData
			Type: Unity.Collections.NativeHashMap`2<Unity.Mathematics.int2, ProjectM.Pathfinding.AStar/NodeData>
			Default Value: 
		Parameter 1:
			Name: current
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 2:
			Name: pathBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer>
			Default Value: 
	Method: EuclidianH:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x052C9A50
		Ram Offset 0x1852cac50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: DiagonalH:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x052C99F0
		Ram Offset 0x1852cabf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: start
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: end
			Type: Unity.Mathematics.int2
			Default Value: 
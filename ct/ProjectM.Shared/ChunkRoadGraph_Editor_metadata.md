Type: ProjectM.Terrain.ChunkRoadGraph_Editor:
	Base Class: 
		System.Object

	Interfaces:

	Field: Nodes
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: TryGetBusStop:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02D1D150
		Ram Offset 0x182d1e350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: busStopGuid
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 1:
			Name: busStop
			Type: ProjectM.Terrain.ChunkRoadNode_Editor
			Default Value: 
	Method: NewNode:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkRoadNode_Editor
		File Offset 0x02D1CCB0
		Ram Offset 0x182d1deb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: nodeType
			Type: ProjectM.Terrain.ChunkRoadNodeType
			Default Value: 
		Parameter 2:
			Name: roadType
			Type: ProjectM.Terrain.RoadTypeAsset
			Default Value: 
	Method: RemoveNode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D020
		Ram Offset 0x182d1e220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instance
			Type: ProjectM.Terrain.ChunkRoadNode_Editor
			Default Value: 
		Parameter 1:
			Name: allowEdgeNodeRemoval
			Type: System.Boolean
			Default Value: 
	Method: RemoveAllNeighbours:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1CF40
		Ram Offset 0x182d1e140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instance
			Type: ProjectM.Terrain.ChunkRoadNode_Editor
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D270
		Ram Offset 0x182d1e470
		Virtual Method Slot: 65535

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
		File Offset 0x013BC480
		Ram Offset 0x1813bd080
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
		File Offset 0x013BBFE0
		Ram Offset 0x1813bcbe0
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
		File Offset 0x013BC350
		Ram Offset 0x1813bcf50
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
		File Offset 0x013BC270
		Ram Offset 0x1813bce70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instance
			Type: ProjectM.Terrain.ChunkRoadNode_Editor
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BC5A0
		Ram Offset 0x1813bd1a0
		Virtual Method Slot: 65535

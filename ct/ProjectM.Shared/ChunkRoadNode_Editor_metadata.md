Type: ProjectM.Terrain.ChunkRoadNode_Editor:
	Base Class: 
		System.Object

	Interfaces:

	Field: Position
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Rotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: WaitDuration
		Type: ProjectM.BasicTimerSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RoadType
		Type: ProjectM.Terrain.RoadTypeAsset
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Neighbours
		Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkRoadNode_Editor>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _NodeType
		Type: ProjectM.Terrain.ChunkRoadNodeType
		Offset in Defining Type: 0x48
		Has Default: False

	Field: BusStopName
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _BusStopGuid
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _EdgeNodeId
		Type: ProjectM.Terrain.ChunkEdgeNodeId
		Offset in Defining Type: 0x68
		Has Default: False

	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkRoadNodeType
		File Offset 0x00C76AF0
		Ram Offset 0x180c77cf0
		Virtual Method Slot: 65535

	Method: get_BusStopGuid:
		Accessibility: Public
		Return Type: ProjectM.AssetGuid
		File Offset 0x02D1D860
		Ram Offset 0x182d1ea60
		Virtual Method Slot: 65535

	Method: get_EdgeNodeId:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkEdgeNodeId
		File Offset 0x00F63330
		Ram Offset 0x180f64530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D650
		Ram Offset 0x182d1e850
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D710
		Ram Offset 0x182d1e910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 2:
			Name: waitDuration
			Type: ProjectM.BasicTimerSettings
			Default Value: 
		Parameter 3:
			Name: nodeType
			Type: ProjectM.Terrain.ChunkRoadNodeType
			Default Value: 
		Parameter 4:
			Name: roadType
			Type: ProjectM.Terrain.RoadTypeAsset
			Default Value: 
		Parameter 5:
			Name: busStopName
			Type: System.String
			Default Value: 
		Parameter 6:
			Name: busStopGuid
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 7:
			Name: edgeNodeId
			Type: ProjectM.Terrain.ChunkEdgeNodeId
			Default Value: 
	Method: ChangeNodeType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D3B0
		Ram Offset 0x182d1e5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nodeType
			Type: ProjectM.Terrain.ChunkRoadNodeType
			Default Value: 
	Method: UnbindNodeTypeFields:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D580
		Ram Offset 0x182d1e780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allowEdgeNodeRemoval
			Type: System.Boolean
			Default Value: 
	Method: AddNeighbour:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D2F0
		Ram Offset 0x182d1e4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: ProjectM.Terrain.ChunkRoadNode_Editor
			Default Value: 
	Method: RemoveNeighbour:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D1D500
		Ram Offset 0x182d1e700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: neighbour
			Type: ProjectM.Terrain.ChunkRoadNode_Editor
			Default Value: 
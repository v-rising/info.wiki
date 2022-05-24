Type: ProjectM.Terrain.SerializableChunkRoadNode:
	Base Class: 
		System.Object

	Interfaces:

	Field: Position
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x10
		Has Default: False

	Field: RoadType
		Type: ProjectM.Terrain.RoadTypeAsset
		Offset in Defining Type: 0x20
		Has Default: False

	Field: NodeType
		Type: ProjectM.Terrain.ChunkRoadNodeType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BusStopName
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BusStopGuid
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EdgeNodeId
		Type: ProjectM.Terrain.ChunkEdgeNodeId
		Offset in Defining Type: 0x48
		Has Default: False

	Field: NeighbourIndexes
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Rotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x58
		Has Default: False

	Field: WaitDuration
		Type: ProjectM.BasicTimerSettings
		Offset in Defining Type: 0x68
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015378E0
		Ram Offset 0x1815384e0
		Virtual Method Slot: 65535

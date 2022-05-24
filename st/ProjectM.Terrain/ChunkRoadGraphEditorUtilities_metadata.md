Type: ProjectM.Terrain.ChunkRoadGraphEditorUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: ToSerializedNetwork:
		Accessibility: Public
		Return Type: ProjectM.Terrain.SerializedChunkRoadGraph
		File Offset 0x01808DB0
		Ram Offset 0x1818099b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graph
			Type: ProjectM.Terrain.ChunkRoadGraph_Editor
			Default Value: 
		Parameter 1:
			Name: ownerName
			Type: System.String
			Default Value: 
	Method: FromSerializedNetwork:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkRoadGraph_Editor
		File Offset 0x01808110
		Ram Offset 0x181808d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: serializedRoadGraph
			Type: ProjectM.Terrain.SerializedChunkRoadGraph
			Default Value: 
	Method: RefreshEdgeNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01808720
		Ram Offset 0x181809320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileMap
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: graph
			Type: ProjectM.Terrain.ChunkRoadGraph_Editor
			Default Value: 
	Method: InsertMissingEdgeNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018085D0
		Ram Offset 0x1818091d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graph
			Type: ProjectM.Terrain.ChunkRoadGraph_Editor
			Default Value: 
		Parameter 1:
			Name: edgeNodes
			Type: System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkEdgeNodeId, ProjectM.Terrain.ChunkRoadNode_Editor>
			Default Value: 
		Parameter 2:
			Name: nodeIdsToValidate
			Type: System.Collections.Generic.HashSet`1<ProjectM.Terrain.ChunkEdgeNodeId>
			Default Value: 
		Parameter 3:
			Name: edgeType
			Type: ProjectM.Terrain.ChunkEdge
			Default Value: 
		Parameter 4:
			Name: edge
			Type: ProjectM.Terrain.ChunkEdgeTemplate
			Default Value: 
		Parameter 5:
			Name: edgeDirection
			Type: ProjectM.Terrain.ChunkEdgeDirection
			Default Value: 
		Parameter 6:
			Name: edgeOffsetMatrix
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 7:
			Name: customEdgePathNodes
			Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>
			Default Value: 
	Method: AddEdgeNodes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01807DC0
		Ram Offset 0x1818089c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graph
			Type: ProjectM.Terrain.ChunkRoadGraph_Editor
			Default Value: 
		Parameter 1:
			Name: edgeNodes
			Type: System.Collections.Generic.Dictionary`2<ProjectM.Terrain.ChunkEdgeNodeId, ProjectM.Terrain.ChunkRoadNode_Editor>
			Default Value: 
		Parameter 2:
			Name: nodeIdsToValidate
			Type: System.Collections.Generic.HashSet`1<ProjectM.Terrain.ChunkEdgeNodeId>
			Default Value: 
		Parameter 3:
			Name: edgeType
			Type: ProjectM.Terrain.ChunkEdge
			Default Value: 
		Parameter 4:
			Name: edgeDirection
			Type: ProjectM.Terrain.ChunkEdgeDirection
			Default Value: 
		Parameter 5:
			Name: edgeOffsetMatrix
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 6:
			Name: edgePathNodes
			Type: System.Collections.Generic.List`1<ProjectM.Terrain.ChunkEdgePathNode>
			Default Value: 
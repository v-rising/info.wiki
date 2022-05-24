Type: ProjectM.Terrain.ChunkEdgeTemplate:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:

	Field: Data
		Type: ProjectM.Terrain.ChunkEdgeData
		Offset in Defining Type: 0x18
		Has Default: False

	Method: GetEdgeFrom:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkEdgeData
		File Offset 0x032D5D30
		Ram Offset 0x1832d6f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: sourceEdge
			Type: ProjectM.Terrain.ChunkEdge
			Default Value: 
	Method: IsEdgeSymmetric:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D6140
		Ram Offset 0x1832d7340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkData
			Type: ProjectM.Terrain.TerrainTileMapData
			Default Value: 
		Parameter 1:
			Name: edge
			Type: ProjectM.Terrain.ChunkEdge
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535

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
		File Offset 0x01806EA0
		Ram Offset 0x181807aa0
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
		File Offset 0x018072B0
		Ram Offset 0x181807eb0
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
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535

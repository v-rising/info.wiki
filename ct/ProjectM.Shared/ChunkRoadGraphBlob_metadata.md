Type: ProjectM.Terrain.ChunkRoadGraphBlob:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Terrain.ChunkRoadGraphBlob/Node
		ProjectM.Terrain.ChunkRoadGraphBlob/EdgeNode
		ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode

	Field: Nodes
		Type: Unity.Entities.BlobArray`1<ProjectM.Terrain.ChunkRoadGraphBlob/Node>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EdgeNodes
		Type: Unity.Entities.BlobArray`1<ProjectM.Terrain.ChunkRoadGraphBlob/EdgeNode>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BusStops
		Type: Unity.Entities.BlobArray`1<ProjectM.Terrain.ChunkRoadGraphBlob/BusStopNode>
		Offset in Defining Type: 0x10
		Has Default: False

Type: ProjectM.Terrain.ChunkEdgeUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: RotateChunkEdgeToWorldSpace:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkEdge
		File Offset 0x027BC6D0
		Ram Offset 0x1827bd8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkRotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 1:
			Name: chunkSpaceEdge
			Type: ProjectM.Terrain.ChunkEdge
			Default Value: 
	Method: RotateWorldEdgeToChunkSpace:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkEdge
		File Offset 0x027BC730
		Ram Offset 0x1827bd930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkRotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 1:
			Name: worldSpaceEdge
			Type: ProjectM.Terrain.ChunkEdge
			Default Value: 
Type: ProjectM.Terrain.ChunkEdgeUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Method: RotateChunkEdgeToWorldSpace:
		Accessibility: Public
		Return Type: ProjectM.Terrain.ChunkEdge
		File Offset 0x00FBFEC0
		Ram Offset 0x180fc0ac0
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
		File Offset 0x00FBFF20
		Ram Offset 0x180fc0b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunkRotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
		Parameter 1:
			Name: worldSpaceEdge
			Type: ProjectM.Terrain.ChunkEdge
			Default Value: 
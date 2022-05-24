Type: ProjectM.LineOfSightUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: LineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DA74C0
		Ram Offset 0x180da80c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startWorldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: endWorldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: eyeHeight
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 4:
			Name: chunkLineOfSightFromEntity
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight>
			Default Value: 
		Parameter 5:
			Name: chunkGameplayHeightsFromEntity
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights>
			Default Value: 
	Method: AiLineOfSight:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DA72C0
		Ram Offset 0x180da7ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startWorldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: endWorldPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 3:
			Name: chunkLineOfSightFromEntity
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight>
			Default Value: 
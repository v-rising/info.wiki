Type: OffsetStaticTransformIndexJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetStaticTransformIndexJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.StaticTransformIndex> nativeArray = .GetNativeArray<ProjectM.StaticTransformIndex>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    ProjectM.Terrain.TerrainChunk terrainChunk = this.TerrainChunk
		    local7 += 1
		    local8. = terrainChunk

		    System.Int32 count2 = chunk.Count
		endif
        
		return



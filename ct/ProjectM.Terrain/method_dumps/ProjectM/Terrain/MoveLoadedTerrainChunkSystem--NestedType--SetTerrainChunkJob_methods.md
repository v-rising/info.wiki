Type: SetTerrainChunkJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetTerrainChunkJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk> nativeArray = .GetNativeArray<ProjectM.Terrain.TerrainChunk>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    ProjectM.Terrain.TerrainChunk newValue = this.NewValue
		    local8. = newValue
		    local7 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



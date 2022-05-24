Type: SetParentTerrainJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/SetParentTerrainJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<ProjectM.Terrain.ParentTerrain> nativeArray = .GetNativeArray<ProjectM.Terrain.ParentTerrain>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		    Unity.Entities.Entity newTerrain = this.NewTerrain
		    local8. = newTerrain
		    local7 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



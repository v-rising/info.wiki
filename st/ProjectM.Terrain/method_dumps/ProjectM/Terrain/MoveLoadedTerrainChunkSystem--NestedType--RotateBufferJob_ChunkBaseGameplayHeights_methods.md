Type: RotateBufferJob_ChunkBaseGameplayHeights


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/RotateBufferJob_ChunkBaseGameplayHeights
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.ChunkBaseGameplayHeights> bufferAccessor = .GetBufferAccessor<ProjectM.Terrain.ChunkBaseGameplayHeights>()
		ulong local8 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    ProjectM.Shared.RotateArrayJob`1.RotateArray()
		    local8 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



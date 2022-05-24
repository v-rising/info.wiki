Type: UnregisterDeletedAdditionalChunksJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager/UnregisterDeletedAdditionalChunksJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene> nativeArray2 = .GetNativeArray<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene>()
		ulong local9 = 0
		ulong local10 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        [instruction error - managed method being called is null]

		        if (boolean != False)

		            System.Boolean boolean2 = .Remove(local9) //(TKey key)

		            .Add(local9) //(T& value)
		        endif
                

		        .RemoveComponent<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene>(local9) //(Entity e)
		        local10 += 1
		         += 8
		         += 12

		        System.Int32 count2 = chunk.Count
		    endif
            
		    return



Type: CheckIfBlockedJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem/CheckIfBlockedJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Rendering.ChunkWorldRenderBounds chunkComponentData = .GetChunkComponentData<Unity.Rendering.ChunkWorldRenderBounds>()

		Unity.Mathematics.float3 min = .Min

		Unity.Mathematics.float3 max = .Max

		System.Boolean boolean = .Overlaps()

		if (boolean != False)

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()

		    Unity.Collections.NativeArray`1<Unity.Rendering.WorldRenderBounds> nativeArray2 = .GetNativeArray<Unity.Rendering.WorldRenderBounds>()
		    ulong local21 = 0
		    ulong local22 = 0

		    System.Int32 chunkEntityCount = chunk.ChunkEntityCount

		    if (chunkEntityCount > 0)

		        Unity.Mathematics.float3 min2 = chunk.Min

		        Unity.Mathematics.float3 max2 = chunk.Max

		        System.Boolean boolean2 = chunk.Overlaps(local21) //(Aabb other)

		        if (boolean2 != False)

		            .AddComponent<Unity.Rendering.DisableRendering>(local21) //(Entity e)
		        endif
                
		        local22 += 1
		         += 24
		         += 8

		        System.Int32 chunkEntityCount2 = chunk.ChunkEntityCount
		    endif
            
		endif
        
		return



Type: CheckIfNoLongerBlockedJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.HideScenerySystem/CheckIfNoLongerBlockedJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		System.Boolean boolean = .ExecuteChunk(chunkIndex) //(Int32 chunkIndex)

		if (boolean != False)
		    Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.ChunkWorldRenderBounds> chunkWorldRenderBoundsType = this.ChunkWorldRenderBoundsType

		    Unity.Rendering.ChunkWorldRenderBounds chunkComponentData = .GetChunkComponentData<Unity.Rendering.ChunkWorldRenderBounds>()

		    System.Int32 count = chunk.Count
		    System.Int64 local11 = 1
		    System.UInt32 local13 = local11 + 1

		    ..ctor()

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		    Unity.Entities.ComponentTypeHandle`1<Unity.Rendering.WorldRenderBounds> worldRenderBoundsType = this.WorldRenderBoundsType

		    Unity.Collections.NativeArray`1<Unity.Rendering.WorldRenderBounds> nativeArray2 = .GetNativeArray<Unity.Rendering.WorldRenderBounds>()

		    Unity.Mathematics.float3 min = .Min

		    Unity.Mathematics.float3 max = .Max
		    ulong local23 = 0

		    if ( > local23)

		        System.Boolean boolean2 = local23.Overlaps()

		        if (boolean2 != False)
		            ulong local28 = 0

		            System.Int32 count2 = chunk.Count

		            if (count2 > 0)

		                Unity.Mathematics.float3 min2 = chunk.Min
		                System.Single single = min2.z

		                Unity.Mathematics.float3 max2 = .Max
		                System.Single single2 = max2.z

		                System.Boolean boolean3 = .Overlaps(local28) //(Aabb other)
		                System.Int32 1 = 1
		                System.Int32 24 = 24
		                System.Boolean local38 = count2 != 0
		                local23 += 1
		                local4. = local38

		                System.Int32 count3 = chunk.Count
		            endif
                    
		            local23 += 1
		            local23 += 24
		        endif
                
		        ulong local41 = 0

		        System.Int32 count4 = chunk.Count

		        if (count4 <= 0)
                    goto INSN_1811E7314
                endif

		        if (constant32 != 0)
                    goto INSN_1811E72FF
                endif

		        .RemoveComponent<Unity.Rendering.DisableRendering>(local41) //(Entity e)

		        INSN_1811E72FF:
		        local23 += 1
		        local23 += 1

		        System.Int32 count5 = chunk.Count

		        INSN_1811E7314:
		    endif
            
		    return



Type: OffsetSurfaceFluffJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetSurfaceFluffJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.SurfaceFluffBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Terrain.SurfaceFluffBuffer>()
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        [instruction error - managed method being called is null]

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()

		        Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.math.mul()

		        Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		        System.Single single = position.z

		        Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()
		        ulong local36 = 0

		        [instruction error - managed method being called is null]

		        .set_Item(local6, local36) //(Int32 index, T value)
		        local6 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    local6 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



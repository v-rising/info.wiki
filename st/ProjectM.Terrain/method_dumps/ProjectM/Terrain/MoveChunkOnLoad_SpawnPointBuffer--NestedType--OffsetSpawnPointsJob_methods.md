Type: OffsetSpawnPointsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveChunkOnLoad_SpawnPointBuffer/OffsetSpawnPointsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.SpawnPointBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.SpawnPointBuffer>()
		ulong local7 = 0
		ulong local8 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item
		    ulong local11 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item2 = .Item
		          = .

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()

		        Unity.Mathematics.float3 position = MathExtensions.GetPosition()
		        ulong local32 = 0
		        System.Single single = position.z

		        Unity.Mathematics.quaternion rotation = MathExtensions.GetRotation()

		        Unity.Mathematics.quaternion quaternion = Unity.Mathematics.math.mul()

		        .set_Item(local11, local32) //(Int32 index, T value)
		        local11 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    local8 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



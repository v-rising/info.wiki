Type: ChunkAllocator


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
	System.Boolean get_IsValid()

		System.Boolean isCreated = this.IsCreated

		if (isCreated != False)

		    System.Boolean isCreated2 = .IsCreated

		    if (isCreated2 != False)

		        System.Boolean isCreated3 = .IsCreated

		        if (isCreated3 != False)

		            System.Boolean isCreated4 = .IsCreated
		            return isCreated4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
	System.Void .ctor(System.Int32 maxActiveTextureCount)
		ulong local2 = 0
		System.Int32 8 = 8
		System.Int32 4 = 4

		..ctor(8, 4) //(Int32 capacity, Allocator allocator)
		ulong local3 = 0
		this.ActiveTerrainChunks = local2
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local4 = 0
		this.FreeTextures = local3
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local5 = 0
		this.NewTextureIndexes = local4

		..ctor()
		this.TextureIndexData = local5
		ulong local7 = 0

		if (maxActiveTextureCount > 0)

		    .Enqueue(local7) //(T value)
		    local7 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
	System.Void Dispose()

		this.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
	System.Byte AllocateChunk(ProjectM.Terrain.TerrainChunk terrainChunk, System.Int32 currentFrame)
		ulong local3 = 0

		System.Byte byte = .Dequeue()
		currentFrame. = 0

		this.set_Item(terrainChunk, byte) //(TKey key, TValue value)

		.Add()
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
	System.Boolean DeallocateChunk(ProjectM.Terrain.TerrainChunk terrainChunk)
		ulong local2 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = this.Remove(terrainChunk) //(TKey key)
		    ulong local7 = 0
		    Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceTextureManager/TextureIndexData> textureIndexData = this.TextureIndexData
		    textureIndexData.m_Length = local7

		    .Add()

		    .Enqueue(local3) //(T value)
		    return True
		endif
        
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
	System.Void FindOldestAllocation(System.Int32& minFrameValue, System.Byte& minFrameIndex)
		ulong local3 = 0

		if ( > 0)
		    System.Int32 0 = 0

		    if ( < constant3)
		        minFrameIndex.m_value = local3
		        minFrameValue.m_value = 0
		    endif
            
		    local3 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTextureManager/ChunkAllocator
	System.Void DeallocateAllActiveChunks()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<TKey> keyArray = .GetKeyArray()

		while (local2 < )

		    System.Boolean boolean = this.DeallocateChunk()
		    local2 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local7 != 0)
            goto INSN_181080AE1
        endif
		return

		INSN_181080AE1:



Type: OffsetBatchedSurfaceFluffJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetBatchedSurfaceFluffJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local5 = 0

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffTransform> bufferAccessor = .GetBufferAccessor<ProjectM.Terrain.BatchedFluffTransform>()

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffTiles> bufferAccessor2 = .GetBufferAccessor<ProjectM.Terrain.BatchedFluffTiles>()
		ulong local9 = 0

		System.Int32 count = chunk.Count

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = chunk.Item

		    System.Int32 length = chunk.Length

		    if (length > 0)

		        ProjectM.Terrain.BatchedFluffTiles item3 = chunk.Item
		        ProjectM.Tiles.TileRotation tileRotation = this.TileRotation
		        System.Int32 -160 = 4294967136

		        ProjectM.Tiles.TileUtility.RotateTilePosition()
		         += 160
		         += 160

		        chunk.set_Item(local5, tileRotation) //(Int32 index, T value)
		        local5 += 1

		        System.Int32 length2 = chunk.Length
		    endif
            
		    local5 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



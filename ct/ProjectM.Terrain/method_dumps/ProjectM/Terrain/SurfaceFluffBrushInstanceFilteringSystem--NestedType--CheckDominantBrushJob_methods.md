Type: CheckDominantBrushJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushInstanceFilteringSystem/CheckDominantBrushJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> batchedFluffSegmentDataType = this.BatchedFluffSegmentDataType
		ulong local5 = 0
		ulong local6 = 0

		Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffSegmentData> nativeArray = .GetNativeArray<ProjectM.Terrain.BatchedFluffSegmentData>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTiles> batchedFluffTileType = this.BatchedFluffTileType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffTiles> bufferAccessor = .GetBufferAccessor<ProjectM.Terrain.BatchedFluffTiles>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> batchedChunkFluffEditorBrushType = this.BatchedChunkFluffEditorBrushType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> bufferAccessor2 = .GetBufferAccessor<ProjectM.Terrain.BatchedChunkFluffEditorBrushes>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffEntityData> batchedFluffEntitiesType = this.BatchedFluffEntitiesType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffEntityData> bufferAccessor3 = .GetBufferAccessor<ProjectM.Terrain.BatchedFluffEntityData>()
		ulong local15 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .
		      = .
		      = .

		    System.Boolean boolean = ProjectM.Terrain.CalculateDirtyFluffChunksSystem.CheckIfSegmentIsDirty()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item = this.Item

		        Unity.Collections.NativeArray`1<T> nativeArray2 = this.AsNativeArray()

		        Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		        Unity.Collections.NativeArray`1<T> nativeArray3 = this.AsNativeArray()

		        Unity.Entities.DynamicBuffer`1<T> item3 = this.Item

		        Unity.Collections.NativeArray`1<T> nativeArray4 = this.AsNativeArray()

		        this.UpdateValidBrush()
		    endif
            
		    local6 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushInstanceFilteringSystem/CheckDominantBrushJob
	System.Void UpdateValidBrush(Unity.Entities.Entity terrainEntity, Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffTiles> fluffTileArray, Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffEntityData> fluffData, Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> editorBrusheDatas)

		System.Boolean boolean = .HasComponent(terrainEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    System.Int32 m_Length = fluffTileArray.m_Length

		    if (m_Length > 0)
		        ulong local9 = 0

		        if (constant17 != 0)
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex()

		            System.Int32 length = .Length

		            if (int32 >= length)
                        goto INSN_1828B9568
                    endif

		            ProjectM.Terrain.SurfaceBrushPerTile item2 = .Item
		            System.Boolean local15 = item2 == constant17
		        else
		        endif
                
		        local9 += 1
		    endif
            
		endif
        
		return



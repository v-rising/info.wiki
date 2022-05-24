Type: FilterSurfaceFluffsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> batchedSegmentType = this.BatchedSegmentType
		ulong local5 = 0
		ulong local6 = 0

		Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffSegmentData> nativeArray = .GetNativeArray<ProjectM.Terrain.BatchedFluffSegmentData>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffTiles> batchedFluffTilesType = this.BatchedFluffTilesType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffTiles> bufferAccessor = .GetBufferAccessor<ProjectM.Terrain.BatchedFluffTiles>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffEntityData> batchedFluffEntityDataType = this.BatchedFluffEntityDataType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffEntityData> bufferAccessor2 = .GetBufferAccessor<ProjectM.Terrain.BatchedFluffEntityData>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedFluffVisibilities> batchedFluffVisibilityType = this.BatchedFluffVisibilityType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedFluffVisibilities> bufferAccessor3 = .GetBufferAccessor<ProjectM.Terrain.BatchedFluffVisibilities>()

		System.Int32 count = chunk.Count

		if (count > 0)

		    System.Boolean boolean = ProjectM.Terrain.CalculateDirtyFluffChunksSystem.CheckIfSegmentIsDirty()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item = this.Item

		        Unity.Collections.NativeArray`1<T> nativeArray2 = this.AsNativeArray()

		        Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		        Unity.Collections.NativeArray`1<T> nativeArray3 = this.AsNativeArray()

		        Unity.Entities.DynamicBuffer`1<T> item3 = this.Item

		        Unity.Collections.NativeArray`1<T> nativeArray4 = this.AsNativeArray()

		        Unity.Entities.DynamicBuffer`1<T> item4 = this.Item

		        Unity.Collections.NativeArray`1<T> nativeArray5 = this.AsNativeArray()

		        ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob.FilterFluffs()

		        if ( != local6)
		            Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffBatchData> batchedFluffBatchDataType = this.BatchedFluffBatchDataType

		            Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffBatchData> nativeArray6 = this.GetNativeArray<ProjectM.Terrain.BatchedFluffBatchData>()
		             += local6
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		        endif
                
		        local6 += 1
		         += 72
		        local6 += 28

		        System.Int32 count2 = chunk.Count
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob
	static System.Void FilterFluffs(System.Int32 fluffCount, ProjectM.Terrain.BatchedFluffSegmentData& segmentId, ProjectM.BoundsMinMax dirtySegmentBounds, Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffTiles> fluffTileArray, Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffEntityData> fluffData, Unity.Collections.NativeArray`1<ProjectM.Terrain.SurfaceFluffAllowance> fluffAllowance, ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob/BatchedData& batchedData)
		ulong local7 = 0
		ulong local8 = 0

		[instruction error - managed method being called is null]
		System.Int32 1 = 1
		System.Int32 2 = 2

		segmentId..ctor(fluffCount, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		System.Int32 totalTiles = .GetTotalTiles()

		if (totalTiles == 1)
		    ulong local14 = 0

		    System.Int32 totalTiles2 = .GetTotalTiles()

		    if (totalTiles2 == 1)

		        if (fluffCount > 0)
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Boolean boolean = ProjectM.Terrain.SurfaceFluffFilteringSystem.CheckRootBounds()

		            System.Boolean boolean2 = ProjectM.Terrain.SurfaceFluffFilteringSystem.CheckExtendBounds(local7, local14, 2) //(NativeArray`1& fluffAllowance, Int32 localChunkX, Int32 localChunkY)

		            ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob.SetVisible()
		            local8 += 1
		        else

		            if (fluffCount > 0)
		                System.Int32 0 = 0
		                local24 += local7

		                ProjectM.BoundsMinMax boundsMinMax = .Offset()

		                System.Boolean boolean3 = ProjectM.BoundsMinMax.Intersects()
		                System.Int32 1 = 1
		                System.Boolean local29 = fluffCount != 0
		                boolean3. = local29

		                if (fluffCount == 0)
		                endif
                        

		                [instruction error - managed method being called is null]

		                if (fluffCount <= 0)
                            goto INSN_1828BAEB9
                        endif

		                if (constant21 == 0)
                            goto INSN_1828BAE8D
                        endif
		                //UNKNOWN CLASS OFFSET READ HERE

		                ProjectM.BoundsMinMax boundsMinMax2 = .Offset()

		                ProjectM.BoundsMinMax boundsMinMax3 = .Offset()

		                ProjectM.BoundsMinMax boundsMinMax4 = ProjectM.BoundsMinMax.Intersection()

		                ProjectM.BoundsMinMax boundsMinMax5 = ProjectM.BoundsMinMax.Intersection()
		                ProjectM.BoundsMinMax segmentExtendBounds = segmentId.SegmentExtendBounds

		                ProjectM.BoundsMinMax boundsMinMax6 = ProjectM.BoundsMinMax.Intersection()
		                ProjectM.BoundsMinMax segmentExtendBounds2 = segmentId.SegmentExtendBounds

		                ProjectM.BoundsMinMax boundsMinMax7 = ProjectM.BoundsMinMax.Intersection()

		                System.Boolean boolean4 = ProjectM.Terrain.SurfaceFluffFilteringSystem.CheckRootBounds()

		                System.Boolean boolean5 = ProjectM.Terrain.SurfaceFluffFilteringSystem.CheckExtendBounds()

		                ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob.SetVisible()

		                INSN_1828BAE8D:
		                local8 += 1
		                local8 += 1
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob
	static System.Void SetVisible(Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffEntityData>& fluffData, ProjectM.Terrain.SurfaceFluffFilteringSystem/FilterSurfaceFluffsJob/BatchedData& batchedData, System.Int32 fluffIndex, ProjectM.Terrain.BatchedFluffEntityData fluff, System.Boolean validFiltering)
		ulong local5 = 0
		if ( != local5) System.Boolean local6 = fluff.ValidBrush
		System.Boolean local7 = local6 != False
		System.Boolean local8 = constant3 != local7
		fluffIndex.m_value = local7
		return



Type: SetBrushSegmentsEnabledJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SetBrushSegmentsEnabledJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .GetNativeArray()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> batchedFluffSegmentDataType = this.BatchedFluffSegmentDataType

		Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffSegmentData> nativeArray2 = .GetNativeArray<ProjectM.Terrain.BatchedFluffSegmentData>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> batchedChunkFluffEditorBrushType = this.BatchedChunkFluffEditorBrushType

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> bufferAccessor = .GetBufferAccessor<ProjectM.Terrain.BatchedChunkFluffEditorBrushes>()
		ulong local14 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .
		      = .
		      = .

		    System.Boolean boolean = ProjectM.Terrain.CalculateDirtyFluffChunksSystem.CheckIfSegmentIsDirty()

		    if (boolean != False)
		        EntityCommandBufferSafe commandBuffer = this.CommandBuffer

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()

		        this.UpdateEditorBrushActive()
		    endif
            
		    local6 += 1
		     += 8

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SetBrushSegmentsEnabledJob
	System.Void UpdateEditorBrushActive(Unity.Entities.Entity terrainEntity, ProjectM.Terrain.BatchedFluffSegmentData& segmentData, Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedChunkFluffEditorBrushes> editorBrushes, ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/SetBrushSegmentsEnabledJob/BatchedData batchedData)
		ProjectM.BoundsMinMax segmentExtendBounds = segmentData.SegmentExtendBounds
		ulong local8 = 0

		System.Boolean boolean = this.Contains()

		if (boolean != False)
		    ulong local10 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item

		        System.Boolean boolean2 = .Equals(terrainEntity) //(Entity entity)

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_18108A7D7
                    endif
		        endif
                
		        local10 += 1

		        System.Int32 length2 = .Length

		        INSN_18108A7D7:

		        ..ctor(local10) //(T value)
		    endif
            
		    ulong local18 = 0

		    System.Int32 value = .Value

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    System.Int32 m_Length = editorBrushes.m_Length

		    if (m_Length <= 0)
                goto INSN_18108A8FC
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local23 = 0

		    if ( == local23)
                goto INSN_18108A8DD
            endif

		    System.Byte item3 = .Item

		    if (item3 != constant44)
                goto INSN_18108A8DF
            endif

		    INSN_18108A8DD:

		    INSN_18108A8DF:
		    local10 += 1

		    INSN_18108A8FC:

		    if (local18 != 0)
                goto INSN_18108A927
            endif

		    .AddComponent<Unity.Rendering.DisableRendering>()

		    INSN_18108A927:

		    .RemoveComponent<Unity.Rendering.DisableRendering>()

		    UnityEngine.Debug.LogWarning("SetBrushSegmentsEnabledJob - Shouldn't ever happen, right?") //(Object message)
		endif
        
		return



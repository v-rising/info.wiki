Type: FindSegments


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/FindSegments
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> batchedFluffSegmentDataType = this.BatchedFluffSegmentDataType

		Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffSegmentData> nativeArray = .GetNativeArray<ProjectM.Terrain.BatchedFluffSegmentData>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .
		      = .
		      = .

		    this.AddSegmentIfRelevant()
		    local7 += 1

		    System.Int32 count2 = chunk.Count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceFluffBrushFilteringSystem/FindSegments
	System.Void AddSegmentIfRelevant(ProjectM.Terrain.BatchedFluffSegmentData chunkSegmentId)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.Terrain.CalculateDirtyFluffChunksSystem.CheckIfSegmentIsDirty()

		if (boolean != False)
		    Unity.Mathematics.int2 int2 = chunkSegmentId.SegmentExtendBounds.Max

		    System.Boolean boolean2 = .Add()

		    if (boolean2 != False)

		        this.Add()

		        .Add()
		    endif
            
		    return



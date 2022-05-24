Type: OffsetBatchedFluffSegmentData


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MoveLoadedTerrainChunkSystem/OffsetBatchedFluffSegmentData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.BatchedFluffSegmentData> valueType = this.ValueType

		Unity.Collections.NativeArray`1<ProjectM.Terrain.BatchedFluffSegmentData> nativeArray = .GetNativeArray<ProjectM.Terrain.BatchedFluffSegmentData>()
		ulong local7 = 0

		System.Int32 count = chunk.Count

		if (count > 0)
		      = .
		      = .
		      = .

		    ProjectM.BoundsMinMax boundsMinMax = ProjectM.Terrain.MoveLoadedTerrainChunkSystem.RotateLocalChunkBounds()

		    ProjectM.BoundsMinMax boundsMinMax2 = ProjectM.Terrain.MoveLoadedTerrainChunkSystem.RotateLocalChunkBounds()
		    local7 += 1
		    local8. = local13
		    local8. = 0
		    local8. = local14
		    local8. = local15

		    System.Int32 count2 = chunk.Count
		endif
        
		return



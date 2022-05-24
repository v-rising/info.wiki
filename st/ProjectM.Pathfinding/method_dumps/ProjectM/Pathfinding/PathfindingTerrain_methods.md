Type: PathfindingTerrain


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	System.Int32 TerrainIndexForWorldTile(Unity.Mathematics.int2 worldTile)
		Unity.Mathematics.int2 startSegment = this.StartSegment
		ulong local3 = 0
		System.Int32 local4 = worldTile.x
		local4 -= il2cppMethodInfo
		worldTile -= il2cppMethodInfo
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	System.Boolean SegmentOutOfBounds(Unity.Mathematics.int2 localSegment)
		ulong local2 = 0
		System.Int32 local3 = localSegment.x
		System.Int32 local4 = localSegment.x

		if (local3 == 0)

		    if (local3 == 0)
		        Unity.Mathematics.int2 segmentCount = this.SegmentCount
		        System.Boolean local6 = localSegment <= segmentCount
		        System.Boolean local7 = localSegment <= segmentCount

		        if (localSegment < segmentCount)
		            return local2
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	System.Boolean SegmentExists(Unity.Mathematics.int2 localSegment)
		localSegment += localSegment
		System.Int32 local3 = localSegment.x
		return localSegment



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	System.Int32 SegmentIndexFromSegment(Unity.Mathematics.int2 localSegment)
		localSegment += localSegment
		return localSegment



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	Unity.Mathematics.int2 LocalSegmentFromWorldTile(Unity.Mathematics.int2 worldTile)
		Unity.Mathematics.int2 startSegment = this.StartSegment
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		System.UInt64 local7 = (System.UInt64) worldTile / 40
		local6 += local6
		local7 += local7
		local6 -= startSegment
		local6 -= startSegment
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	System.Void FillSegment(Unity.Mathematics.int2 localSegment)
		Unity.Mathematics.int2 startSegment = this.StartSegment
		ulong local3 = 0
		startSegment += localSegment
		startSegment += localSegment
		 += localSegment

		System.Boolean boolean = .TryGetCoreChunk()

		if (boolean == False)
		    ulong local9 = 0

		    [instruction error - managed method being called is null]
		    ulong local10 = 0

		    if (constant7 != 0)

		        .Increment()

		        if (constant7 == 0)
		        endif
                

		        if (constant7 >= localSegment)
                    goto INSN_183BB98AE
                endif
		        local9 += constant7

		        while (constant7 < localSegment)
		             += local3
		            local9 += constant5
		            System.Int32 local13 = localSegment.x
		            local13 -= constant7
		            local9.m_value = local10
		            System.Int32 5 = 5
		            local9. = local10
		            local13 += 18446744073709551611
		             += 1
		            local9 += 
		        endwhile
                
		        goto INSN_183BB97BE
                
		    else

		        [instruction error - managed method being called is null]
		         -= boolean
		         -= boolean

		        Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData> bufferFromEntity = .GetBufferFromEntity()

		        NativeArrayUtilities.CopyArrayArea<ProjectM.Pathfinding.TerrainData>()
		         += 40

		        [instruction error - managed method being called is null]
		    endif
            
		    localSegment += localSegment
		    System.Int32 local22 = localSegment.x
		    Unity.Collections.NativeArray`1<System.Boolean> filledSegments = this.FilledSegments
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	System.Void Debug(System.Int32 tileIndex, System.Single g, System.Single h)
		ulong local4 = 0

		if ( != local4)
		    Unity.Collections.NativeArray`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> solverDebugData = this.SolverDebugData
		    solverDebugData.m_Length = local6
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	static System.Void SetupSearchArea(ProjectM.BoundsMinMax searchBounds, Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> pathRequestFilledSegmentElements, Unity.Collections.Allocator allocator, Unity.Collections.NativeArray`1<ProjectM.Pathfinding.TerrainData>& terrainData)
		System.Int32 local4 = allocator.value__

		ProjectM.Pathfinding.PathfindingTerrain.SegmentDataForBounds()
		ulong local12 = 0

		..ctor()
		terrainData.m_Buffer = local12
		System.UInt64 local14 = local7 * local7

		pathRequestFilledSegmentElements.ResizeUninitialized(local14) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingTerrain
	static System.Void SegmentDataForBounds(ProjectM.BoundsMinMax searchBounds, Unity.Mathematics.int2& startSegment, Unity.Mathematics.int2& segmentCount)
		System.Single local4 =  / 40
		System.Single local5 =  / 40
		startSegment.x = local9
		System.Single local14 = local7 / 40
		 -= constant38
		local19 -= constant38
		segmentCount.x = local20
		return



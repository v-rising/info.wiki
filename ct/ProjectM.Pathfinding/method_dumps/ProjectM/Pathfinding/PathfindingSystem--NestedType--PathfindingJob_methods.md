Type: PathfindingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSystem/PathfindingJob
	System.Void Execute(Unity.Entities.ArchetypeChunk batchInChunk, System.Int32 batchIndex)
		ulong local3 = 0
		ulong local4 = 0
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Pathfinding.PathRequest> pathRequestHandle = this.PathRequestHandle

		Unity.Collections.NativeArray`1<ProjectM.Pathfinding.PathRequest> nativeArray = .GetNativeArray<ProjectM.Pathfinding.PathRequest>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> pathRequestFilledSegmentElementHandle = this.PathRequestFilledSegmentElementHandle

		Unity.Entities.BufferAccessor`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> bufferAccessor = .GetBufferAccessor<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.PathBuffer> pathBufferElementHandle = this.PathBufferElementHandle

		Unity.Entities.BufferAccessor`1<ProjectM.Pathfinding.PathBuffer> bufferAccessor2 = .GetBufferAccessor<ProjectM.Pathfinding.PathBuffer>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> pathRequestSolveDebugElementHandle = this.PathRequestSolveDebugElementHandle

		System.Boolean boolean = batchInChunk.Has<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>(pathRequestSolveDebugElementHandle) //(BufferTypeHandle`1 chunkBufferTypeHandle)
		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> unsmoothedPathBufferElementHandle = this.UnsmoothedPathBufferElementHandle

		System.Boolean boolean2 = batchInChunk.Has<ProjectM.Pathfinding.UnsmoothedPathBuffer>(unsmoothedPathBufferElementHandle) //(BufferTypeHandle`1 chunkBufferTypeHandle)

		if (boolean != False)
		    Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> pathRequestSolveDebugElementHandle2 = this.PathRequestSolveDebugElementHandle

		    Unity.Entities.BufferAccessor`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> bufferAccessor3 = batchInChunk.GetBufferAccessor<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>()
		endif
        

		if (boolean2 == False)
            goto INSN_1852CDECF
        endif
		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> unsmoothedPathBufferElementHandle2 = this.UnsmoothedPathBufferElementHandle

		Unity.Entities.BufferAccessor`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> bufferAccessor4 = batchInChunk.GetBufferAccessor<ProjectM.Pathfinding.UnsmoothedPathBuffer>()

		INSN_1852CDECF:
		ulong local23 = 0

		System.Int32 count = batchInChunk.Count

		if (count <= 0)
            goto INSN_1852CE420
        endif

		if (count != 2)
            goto INSN_1852CE3EE
        endif

		Unity.Entities.DynamicBuffer`1<T> item = batchInChunk.Item

		Unity.Entities.DynamicBuffer`1<T> item2 = batchInChunk.Item

		.Clear()

		ProjectM.Pathfinding.PathfindingAgentSize agentSize = ProjectM.Pathfinding.PathfindingUtility.GetAgentSize()

		ProjectM.Pathfinding.PathfindingTerrain.SegmentDataForBounds()

		ProjectM.Pathfinding.PathfindingTerrain.SetupSearchArea()

		if (this.EnableAiDebug != boolean)
            goto INSN_1852CE020
        endif
		ulong local33 = 0
		System.Int32 1 = 1
		System.Int32 2 = 2

		..ctor(local33, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		INSN_1852CE020:

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		.ResizeUninitialized(local33) //(Int32 length)

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		SLSNativeArrayExtensions.Clear<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>()

		Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()

		Unity.Entities.DynamicBuffer`1<System.Boolean> dynamicBuffer = .Reinterpret<System.Boolean>()

		Unity.Collections.NativeArray`1<T> nativeArray4 = .AsNativeArray()
		ulong local42 = 0
		System.Int32 frame = this.Frame
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = this.TerrainChunks

		System.Boolean boolean3 = ProjectM.Pathfinding.PathfindingUtility.TryFindValidTile()

		if (boolean3 == False)
            goto INSN_1852CE3A9
        endif
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.
		  = boolean3.

		ProjectM.Pathfinding.PathfindingSolverResult pathfindingSolverResult = .Solve()

		if (pathfindingSolverResult != 0)
            goto INSN_1852CE3A9
        endif

		if (this.ShowAi == local42)
            goto INSN_1852CE32D
        endif

		if (boolean2 == False)
            goto INSN_1852CE32D
        endif

		Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		.Clear()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1852CE32D
        endif

		ProjectM.Pathfinding.PathBuffer item5 = .Item

		System.Int32 int32 = .Add(item5) //(T elem)
		local42 += 1

		System.Int32 length2 = .Length

		INSN_1852CE32D:

		Unity.Mathematics.int2 int2 = ProjectM.Pathfinding.PathfindingUtility.WorldToPathfindingTile()

		ProjectM.Pathfinding.PathSmoothing.Smooth()

		if (local42 != length2)
            goto INSN_1852CE370
        endif

		INSN_1852CE3A9:
		throw new System.MissingMethodException()

		INSN_1852CE3EE:
		local4 += 1
		 += 80

		System.Int32 count2 = batchInChunk.Count

		INSN_1852CE420:
		return



Type: RoadPathfindingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.RoadPathfindingSystem/RoadPathfindingJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)
		    ulong local6 = 0
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)
		    this.TempResult = local6
		endif
        
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.RoadPathfindingRequest> pathRequestHandle = this.PathRequestHandle

		Unity.Collections.NativeArray`1<ProjectM.Terrain.RoadPathfindingRequest> nativeArray = .GetNativeArray<ProjectM.Terrain.RoadPathfindingRequest>()
		Unity.Entities.BufferTypeHandle`1<ProjectM.Terrain.RoadPathfindingResult> pathResultHandle = this.PathResultHandle

		Unity.Entities.BufferAccessor`1<ProjectM.Terrain.RoadPathfindingResult> bufferAccessor = .GetBufferAccessor<ProjectM.Terrain.RoadPathfindingResult>()
		ulong local12 = 0
		ulong local13 = 0

		System.Int32 count = chunk.Count

		if (count <= 0)
            goto INSN_183BBB268
        endif
		  = .
		  = .
		  = .

		while ("{il2cpp array field local9->}" == 2)

		    Unity.Entities.DynamicBuffer`1<T> item = chunk.Item

		    .Clear()

		    System.Boolean boolean = .HasComponent(local12) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        .Clear()

		        Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		        ulong local24 = 0

		        ProjectM.Terrain.RoadPathfinding/SolverResult solverResult = ProjectM.Terrain.RoadPathfinding.TryFindPath()

		        if (solverResult == 0)

		            Unity.Collections.NativeArray`1<T> nativeArray3 = this.AsArray()

		            Unity.Collections.NativeArray`1<ProjectM.Terrain.RoadPathfindingResult> nativeArray4 = this.Reinterpret<ProjectM.Terrain.RoadPathfindingResult>()

		            .AddRange()
		        else
		        endif
                
		        local9. = local15
		        local9. = local16
		        local9. = local17
		        local9. = local17
		        local12 += 1

		        System.Int32 count2 = chunk.Count
		    endwhile
            
		    goto INSN_183BBB240
            

		    INSN_183BBB268:
		    return



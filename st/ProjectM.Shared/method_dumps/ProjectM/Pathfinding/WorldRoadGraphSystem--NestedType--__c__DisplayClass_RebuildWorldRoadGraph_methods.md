Type: <>c__DisplayClass_RebuildWorldRoadGraph


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph
	System.Void OriginalLambdaBody()
		ulong local2 = 0
		ulong local3 = 0

		System.Int32 length = this.Length
		System.Int32 3 = 3

		..ctor(length, 3) //(Int32 initialCapacity, Allocator allocator)

		System.Int32 length2 = this.Length

		if (local3 < length2)

		    T item = .Item

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    ProjectM.Terrain.ChunkRoadGraph item3 = .Item

		    .Add()
		    local3 += 1
		endif
        

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()
		System.Int32 3 = 3

		ProjectM.Terrain.WorldRoadGraph worldRoadGraph = ProjectM.Terrain.WorldRoadGraphBuilder.BuildWorldRoadGraph()
		this.newGraph = constant38
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = worldRoadGraph.BusStops
		this.newGraph.BusStops = busStops

		.Dispose()

		if (local17 != 0)
            goto INSN_1810009E2
        endif
		return

		INSN_1810009E2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph
	System.Void ReadFromDisplayClass(ProjectM.Pathfinding.WorldRoadGraphSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = displayClass.newGraph.BusStops
		this.chunks = constant1
		ProjectM.Terrain.WorldRoadGraph newGraph = displayClass.newGraph
		this.newGraph = newGraph
		this.newGraph.BusStops = busStops
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph
	System.Void WriteToDisplayClass(ProjectM.Pathfinding.WorldRoadGraphSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = this.newGraph.BusStops
		displayClass.chunks = constant1
		ProjectM.Terrain.WorldRoadGraph newGraph = this.newGraph
		displayClass.newGraph = newGraph
		displayClass.newGraph.BusStops = busStops
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph
	System.Void ScheduleTimeInitialize(ProjectM.Pathfinding.WorldRoadGraphSystem componentSystem, ProjectM.Pathfinding.WorldRoadGraphSystem/<>c__DisplayClass7_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.TerrainChunkMetadata> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Terrain.TerrainChunkMetadata>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_TerrainChunkMetadata_0 = constant12
		this._ComponentDataFromEntity_TerrainChunkMetadata_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.ChunkRoadGraph> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Terrain.ChunkRoadGraph>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ChunkRoadGraph_1 = constant14
		this._ComponentDataFromEntity_ChunkRoadGraph_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph
	static System.Void RunWithoutJobSystem(System.Void* jobData)
		ulong local1 = 0

		System.Boolean isEnabled = Unity.Burst.BurstCompiler.IsEnabled

		if (isEnabled != False)
		    System.IntPtr deferredCompilation = ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph/ProjectM.Pathfinding.RunWithoutJobSystem_000010B5$BurstDirectCall.DeferredCompilation

		    System.Void* iLPPMethodFunctionPointer = Unity.Burst.BurstCompiler.GetILPPMethodFunctionPointer(deferredCompilation) //(IntPtr ilppMethod)
		    ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph/ProjectM.Pathfinding.RunWithoutJobSystem_000010B5$BurstDirectCall.Pointer = iLPPMethodFunctionPointer
		    System.IntPtr pointer = ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph/ProjectM.Pathfinding.RunWithoutJobSystem_000010B5$BurstDirectCall.Pointer

		    if (pointer != 0)
		    endif
            

		    ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph.RunWithoutJobSystem$BurstManaged(jobData) //(Void* jobData)
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return



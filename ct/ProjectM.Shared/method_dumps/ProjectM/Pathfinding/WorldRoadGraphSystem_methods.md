Type: WorldRoadGraphSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	System.Boolean TryGetWorldRoadGraph(ProjectM.Terrain.WorldRoadGraph& worldRoadGraph)
		ProjectM.Terrain.WorldRoadGraph _WorldRoadGraph = this._WorldRoadGraph
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = this._WorldRoadGraph.BusStops
		worldRoadGraph.IsCreated = _WorldRoadGraph
		worldRoadGraph.BusStops = busStops
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	System.Boolean TryGetBusStopPosition(ProjectM.Terrain.BusStopId busStopId, Unity.Mathematics.float3& worldPos)
		ProjectM.Terrain.WorldRoadGraph _WorldRoadGraph = this._WorldRoadGraph
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BusStopId,System.Int32> busStops = this._WorldRoadGraph.BusStops

		System.Boolean boolean = ProjectM.Terrain.WorldRoadGraph.TryGetBusStopPosition()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldAssetSingleton>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.Pathfinding.WorldRoadGraphSystem/RoadGraphInitialized>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._WorldSetupQuery = constant15

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	System.Void OnDestroy()

		.Dispose()
		return
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 112 = 112

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .AddComponent<ProjectM.Pathfinding.WorldRoadGraphSystem/RoadGraphInitialized>(singletonEntity) //(Entity entity)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.WorldAssetChunks> buffer = .GetBuffer<ProjectM.Terrain.WorldAssetChunks>()

		if (this._WorldRoadGraph != local2)

		    .Dispose()
		endif
        
		ulong local16 = 0
		this._WorldRoadGraph = local16
		this._WorldRoadGraph.Blob = local16
		this._WorldRoadGraph.BusStops = local16
		this. = local16

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 112 = 112

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_181CFAE56
        endif
		 += 8

		INSN_181CFAE56:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>RebuildWorldRoadGraph_profilerMarker = this.<>RebuildWorldRoadGraph_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant28 != 0)
            goto INSN_181CFAED1
        endif

		.WriteToDisplayClass()
		return

		INSN_181CFAED1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local4 = 0

		jobRunWithoutJobSystemDelegate..ctor(local4, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Pathfinding.WorldRoadGraphSystem/ProjectM.Pathfinding.<>c__DisplayClass_RebuildWorldRoadGraph.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RebuildWorldRoadGraph", {'constant18' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RebuildWorldRoadGraph_profilerMarker = intPtr
		System.Int64 local11 = 1
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldAssetSingleton>()
		local12[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_WorldAssetSingleton_11 = constant25
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.WorldRoadGraphSystem
	static System.Void Initialize$<>c__DisplayClass_RebuildWorldRoadGraph_RunWithoutJobSystem_000010B5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



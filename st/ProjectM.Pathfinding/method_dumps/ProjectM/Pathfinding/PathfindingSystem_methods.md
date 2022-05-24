Type: PathfindingSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pathfinding.PathRequest>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Pathfinding.PathBuffer>()
		local4[2] = componentType3

		[instruction error - managed method being called is null]
		this._PathfindingQuery = constant22

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant26
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSystem
	System.Void OnUpdate()
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAsync = .GetChunksAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		ProjectM.WorldFrame singleton = .GetSingleton()
		System.Int32 local13 = singleton.Frame

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement1> bufferFromEntity = .GetBufferFromEntity<ProjectM.Pathfinding.PathfindingTerrainDataElement1>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Pathfinding.PathfindingTerrainDataElement2>()
		ulong local17 = 0
		  = bufferFromEntity2.

		System.Boolean boolean = base.HasSingleton<ProjectM.ShowAi>()

		if (boolean != False)

		    ProjectM.ShowAi singleton2 = .GetSingleton<ProjectM.ShowAi>()
		else
		endif
        
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant44 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetupJob", {'constant44' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local24 = 0
		ulong local25 = 0
		System.Int32 constant46 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SolvePath", {'constant46' (constant value of type System.UInt16)}, local24, local25) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant48 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SmoothPath", {'constant48' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Pathfinding.PathRequest> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Pathfinding.PathRequest>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.PathBuffer> bufferTypeHandle2 = .GetBufferTypeHandle<ProjectM.Pathfinding.PathBuffer>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()

		System.Boolean boolean2 = base.HasSingleton<ProjectM.AiDebugEnabled>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> bufferTypeHandle3 = .GetBufferTypeHandle<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.Pathfinding.UnsmoothedPathBuffer> bufferTypeHandle4 = .GetBufferTypeHandle<ProjectM.Pathfinding.UnsmoothedPathBuffer>()
		Unity.Entities.EntityQuery _PathfindingQuery = this._PathfindingQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.
		  = dependency2.

		if (boolean != False)
            goto INSN_183BB94C0
        endif

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobEntityBatchExtensions.ScheduleParallel<ProjectM.Pathfinding.PathfindingSystem/PathfindingJob>()

		base.set_Dependency()
		ProjectM.Terrain.TerrainManager _TerrainManager2 = this._TerrainManager

		Unity.Jobs.JobHandle dependency3 = .Dependency

		_TerrainManager2.AddInputJobHandle()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSystem
	static System.Boolean ExecutePathRequestSynchronously(Unity.Entities.ComponentSystemBase componentSystemBase, Unity.Entities.Entity pathfindingEntity, ProjectM.Pathfinding.PathRequest request, ProjectM.Terrain.TerrainChunkLookup terrainChunks)
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = componentSystemBase.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer> buffer = .GetBuffer<ProjectM.Pathfinding.PathRequestFilledSegmentBuffer>()
		System.Int32 2 = 2
		  = request.

		ProjectM.Pathfinding.PathfindingTerrain.SetupSearchArea()
		  = request.
		ProjectM.Pathfinding.ApproachPathfindingSolver approachSolver = request.Solver.ApproachSolver
		  = request.
		Unity.Entities.Entity agentEntity = request.AgentEntity

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		  = request.
		System.Single agentMapCollisionRadius = request.AgentMapCollisionRadius
		ProjectM.Pathfinding.ApproachPathfindingSolver approachSolver2 = request.Solver.ApproachSolver

		ProjectM.Pathfinding.PathfindingAgentSize agentSize = ProjectM.Pathfinding.PathfindingUtility.GetAgentSize(agentMapCollisionRadius) //(Single mapCollisionRadius)
		  = request.

		ProjectM.Pathfinding.PathfindingTerrain.SegmentDataForBounds()

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement1> bufferFromEntity = .GetBufferFromEntity<ProjectM.Pathfinding.PathfindingTerrainDataElement1>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Pathfinding.PathfindingTerrainDataElement2> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Pathfinding.PathfindingTerrainDataElement2>()
		  = bufferFromEntity2.

		System.Boolean boolean = componentSystemBase.HasSingleton<ProjectM.AiDebugEnabled>()

		System.Boolean boolean2 = .HasComponent<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>(pathfindingEntity) //(Entity entity)

		if (boolean == boolean2)
		    System.Int32 1 = 1
		    ulong local40 = 0
		    System.Int32 2 = 2

		    ..ctor(local40, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathRequestSolveDebugBuffer> buffer2 = .GetBuffer<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>()

		    .ResizeUninitialized()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		    SLSNativeArrayExtensions.Clear<ProjectM.Pathfinding.PathRequestSolveDebugBuffer>()

		    Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()
		endif
        

		Unity.Entities.DynamicBuffer`1<System.Boolean> dynamicBuffer = .Reinterpret<System.Boolean>()

		Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()

		Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer> buffer3 = .GetBuffer<ProjectM.Pathfinding.PathBuffer>()

		.Clear()
		System.Byte byte = request.AgentTerrainPreferences._B4
		  = byte.
		  = request.
		  = byte.
		  = byte.
		  = byte.
		  = byte.
		  = byte.
		  = byte.
		  = byte.
		  = byte.
		  = byte.

		ProjectM.Pathfinding.PathfindingSolverResult pathfindingSolverResult = .Solve()
		System.Int32 local55 = pathfindingSolverResult.value__

		.DestroyEntity(pathfindingEntity) //(Entity entity)
		throw new System.MissingMethodException()
		System.Boolean local57 = local55 == 0
		return local57
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Pathfinding.PathfindingSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowAi>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ShowAi_0 = constant12
		return
		throw new System.NullReferenceException()



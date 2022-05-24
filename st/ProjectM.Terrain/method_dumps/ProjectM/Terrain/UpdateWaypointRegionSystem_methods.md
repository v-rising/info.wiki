Type: UpdateWaypointRegionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._BalanceSettings = constant11

		Unity.Entities.World world = base.World

		ProjectM.Terrain.ChunkObjectManager orCreateSystem = world.GetOrCreateSystem<ProjectM.Terrain.ChunkObjectManager>()
		this._ChunkObjectManager = orCreateSystem
		ulong local7 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._WaypointInPolygonCache = local7
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WaypointRegionPolygon>()
		local8[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygonVertex>()
		local8[1] = componentType2

		[instruction error - managed method being called is null]
		this._WaypointRegionsQuery = constant27

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	System.Void OnDestroy()

		.Dispose()

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)
		    throw new System.MissingMethodException()
		endif
        

		.Dispose()
		ulong local3 = 0
		this._WaypointRegionCache = local3
		this._WaypointRegionCache.m_Length = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	System.Void OnUpdate()
		ulong local3 = 0
		System.Int32 88 = 88
		ulong local7 = 0
		ProjectM.Terrain.ChunkObjectManager _ChunkObjectManager = this._ChunkObjectManager

		_ChunkObjectManager.Complete()
		ProjectM.Terrain.ChunkObjectManager _ChunkObjectManager2 = this._ChunkObjectManager
		ulong local13 = 0
		_ChunkObjectManager2.CollectionJobHandle = local13
		_ChunkObjectManager2.CollectionJobHandle.version = local13

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.UnlockedWaypointElement>()
		  = bufferFromEntity.

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ChunkWaypoint>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _BalanceSettings = this._BalanceSettings

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()
		ProjectM.Terrain.ChunkObjectManager _ChunkObjectManager3 = this._ChunkObjectManager

		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.ChunkWaypointData> chunkWaypointsAsync = .GetChunkWaypointsAsync()

		.Complete()

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)

		    System.Int32 int32 = .CalculateEntityCount()
		    ulong local39 = 0
		    System.Int64 local41 = 1
		    System.Int32 4 = 4

		    ..ctor()
		    this._WaypointRegionCache = local39

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local44 = 0

		    .ScheduleTimeInitialize(this, local39) //(UpdateWaypointRegionSystem componentSystem, <>c__DisplayClass11_1& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>BuildWaypointsRegionCache_entityQuery = this.<>BuildWaypointsRegionCache_entityQuery
		    ulong local48 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>BuildWaypointsRegionCache_profilerMarker = this.<>BuildWaypointsRegionCache_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache>(local44, <>BuildWaypointsRegionCache_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local44) //(IntPtr markerPtr)

		    if (constant54 != 0)
                goto INSN_181120E85
            endif

		    if (local41 == 0)
                goto INSN_181120C29
            endif
		    System.UInt32 local55 = local41 - 1

		    INSN_181120C29:

		    [instruction error - managed method being called is null]
		endif
        
		Unity.Collections.NativeArray`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointRegionCache> _WaypointRegionCache = this._WaypointRegionCache
		Unity.Collections.NativeList`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointInPolygonCache> _WaypointInPolygonCache = this._WaypointInPolygonCache

		System.Int32 length = .Length

		System.Int32 int322 = .Count()

		if (length == int322)
            goto INSN_181120D7F
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local66 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_181120CE7
        endif
		 += 8

		INSN_181120CE7:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>RebuildWaypointToPolygon_profilerMarker = this.<>RebuildWaypointToPolygon_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon>()
		local7 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant74 != 0)
            goto INSN_181120E90
        endif

		if (local7 == 0)
            goto INSN_181120D67
        endif
		System.Int32 -1 = 4294967295

		INSN_181120D67:

		[instruction error - managed method being called is null]

		INSN_181120D7F:

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local79 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_181120DE7
        endif
		 += 8

		INSN_181120DE7:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant91 != 0)
            goto INSN_181120E9B
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_181120E85:

		INSN_181120E90:

		INSN_181120E9B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygonVertex>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WaypointRegionPolygon>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>BuildWaypointsRegionCache_entityQuery = constant36
		this._WaypointRegionsQuery = constant37
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant47 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("BuildWaypointsRegionCache", {'constant47' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>BuildWaypointsRegionCache_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobRunWithoutJobSystemDelegate..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_RebuildWaypointToPolygon.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant57 = 1
		ulong local27 = 0
		ulong local28 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RebuildWaypointToPolygon", {'constant57' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RebuildWaypointToPolygon_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery = ProjectM.Terrain.UpdateWaypointRegionSystem.<>GetEntityQuery_ForUpdateWaypointsMapRegions_From()
		this.<>UpdateWaypointsMapRegions_entityQuery = constant59
		this._UserQuery = constant60
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local34 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local34, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant70 = 1
		ulong local38 = 0
		ulong local39 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateWaypointsMapRegions", {'constant70' (constant value of type System.UInt16)}, local38, local39) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateWaypointsMapRegions_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForBuildWaypointsRegionCache_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygonVertex>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WaypointRegionPolygon>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateWaypointsMapRegions_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.IsConnected>()
		local7[0] = componentType3
		entityQueryDesc.Any = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	static System.Void Initialize$<>c__DisplayClass_BuildWaypointsRegionCache_RunWithoutJobSystem_000001BF$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	static System.Void Initialize$<>c__DisplayClass_RebuildWaypointToPolygon_RunWithoutJobSystem_000001C7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateWaypointsMapRegions_RunWithoutJobSystem_000001CE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



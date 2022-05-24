Type: DirtyTileBoundsManager


	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	Unity.Collections.NativeQueue`1<ProjectM.CustomDirtyTileBoundsEvent> GetDirtyBoundsMergeQueueAsync(Unity.Jobs.JobHandle& boundsOutputDeps)
		  = boundsOutputDeps.
		il2cppMethodInfo. = 
		  = boundsOutputDeps.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void AddInputJobHandle(Unity.Jobs.JobHandle inputDeps)
		Unity.Jobs.JobHandle _InputJobHandle = this._InputJobHandle

		[instruction error - managed method being called is null]
		this._InputJobHandle = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> GetMergedDirtyTileBoundsAndComplete(ProjectM.DirtyTileBoundsType type)
		  = type.
		System.Int64 local2 = il2cppMethodInfo * 56
		ulong local3 = 0
		this += local2

		this.Complete()
		  = type.
		System.Int64 local4 = local2 * 56
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> GetMergedDirtyTileBoundsAsync(ProjectM.DirtyTileBoundsType type, Unity.Jobs.JobHandle& outputDeps)
		  = type.
		System.Int64 local3 = outputDeps * 56
		il2cppMethodInfo. = 
		  = type.
		System.Int64 local4 = local3 * 56
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CustomDirtyTileBoundsEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._NewCustomDirtyWorldBoundQuery = constant17

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local7 = 0
		this._WorldTypeAccessor = constant21
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local8 = 0
		this._DirtyWorldBoundsQueue = local7
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local9 = 0
		this._DirtyWorldBoundsList = local8
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ResultDependencies = local9
		ProjectM.DirtyTileBoundsManager/TileTypeData[] local10 = new ProjectM.DirtyTileBoundsManager/TileTypeData[6]
		this._Datas = local10
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas = this._Datas

		ProjectM.DirtyTileBoundsManager/TileTypeData tileTypeData = ProjectM.DirtyTileBoundsManager/TileTypeData.Create()
		_Datas[0] = constant37
		System.Int32 version = tileTypeData.OutputDeps.version
		_Datas[2] = version
		Unity.Collections.Allocator m_DeprecatedAllocator = tileTypeData.OutputBounds.m_DeprecatedAllocator
		_Datas[4] = m_DeprecatedAllocator
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas2 = this._Datas

		ProjectM.DirtyTileBoundsManager/TileTypeData tileTypeData2 = ProjectM.DirtyTileBoundsManager/TileTypeData.Create()
		_Datas2[7] = constant42
		System.Int32 version2 = tileTypeData2.OutputDeps.version
		_Datas2[9] = version2
		Unity.Collections.Allocator m_DeprecatedAllocator2 = tileTypeData2.OutputBounds.m_DeprecatedAllocator
		_Datas2[11] = m_DeprecatedAllocator2
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas3 = this._Datas

		ProjectM.DirtyTileBoundsManager/TileTypeData tileTypeData3 = ProjectM.DirtyTileBoundsManager/TileTypeData.Create()
		_Datas3[14] = constant47
		System.Int32 version3 = tileTypeData3.OutputDeps.version
		_Datas3[16] = version3
		Unity.Collections.Allocator m_DeprecatedAllocator3 = tileTypeData3.OutputBounds.m_DeprecatedAllocator
		_Datas3[18] = m_DeprecatedAllocator3
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas4 = this._Datas

		ProjectM.DirtyTileBoundsManager/TileTypeData tileTypeData4 = ProjectM.DirtyTileBoundsManager/TileTypeData.Create()
		_Datas4[21] = constant52
		System.Int32 version4 = tileTypeData4.OutputDeps.version
		_Datas4[23] = version4
		Unity.Collections.Allocator m_DeprecatedAllocator4 = tileTypeData4.OutputBounds.m_DeprecatedAllocator
		_Datas4[25] = m_DeprecatedAllocator4
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas5 = this._Datas

		ProjectM.DirtyTileBoundsManager/TileTypeData tileTypeData5 = ProjectM.DirtyTileBoundsManager/TileTypeData.Create()
		_Datas5[28] = constant57
		System.Int32 version5 = tileTypeData5.OutputDeps.version
		_Datas5[30] = version5
		Unity.Collections.Allocator m_DeprecatedAllocator5 = tileTypeData5.OutputBounds.m_DeprecatedAllocator
		_Datas5[32] = m_DeprecatedAllocator5
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas6 = this._Datas

		ProjectM.DirtyTileBoundsManager/TileTypeData tileTypeData6 = ProjectM.DirtyTileBoundsManager/TileTypeData.Create()
		_Datas6[35] = constant62
		System.Int32 version6 = tileTypeData6.OutputDeps.version
		_Datas6[37] = version6
		Unity.Collections.Allocator m_DeprecatedAllocator6 = tileTypeData6.OutputBounds.m_DeprecatedAllocator
		_Datas6[39] = m_DeprecatedAllocator6

		Unity.Entities.World world = base.World

		ProjectM.SerializeBarrier existingSystem = world.GetExistingSystem<ProjectM.SerializeBarrier>()
		this._SerializeBarrier = existingSystem
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void OnDestroy()

		.Complete()
		ulong local2 = 0
		this._DirtyWorldBoundsOutputDeps = local2
		this._DirtyWorldBoundsOutputDeps.version = local2

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas = this._Datas
		ulong local4 = 0
		ulong local5 = 0

		while (local4 < _Datas.Length)
		    System.Int64 local6 = local5 * 56
		    local6 += constant18

		    local6.Dispose()
		    ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas2 = this._Datas
		    local5 += 1
		    local4 = local5
		endwhile
        
		this._Datas = 0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void OnUpdate()
		System.Int32 80 = 80

		.Complete()
		ulong local3 = 0
		this._InputJobHandle = local3
		this._InputJobHandle.version = local3

		.Complete()
		ulong local5 = 0
		this._DirtyWorldBoundsOutputDeps = local5
		this._DirtyWorldBoundsOutputDeps.version = local5

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)
		    ProjectM.SerializeBarrier _SerializeBarrier = this._SerializeBarrier

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.CustomDirtyTileBoundsEvent> componentTypeHandle = .GetComponentTypeHandle<ProjectM.CustomDirtyTileBoundsEvent>()

		    Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.PrefabGUID>()
		    Unity.Entities.EntityQuery _NewCustomDirtyWorldBoundQuery = this._NewCustomDirtyWorldBoundQuery

		    Unity.Jobs.JobHandle dependency = .Dependency

		    Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.DirtyTileBoundsManager/CheckForDirtyTileBounds_AddCustomDirtyWorldBounds>()

		    base.set_Dependency()
		    ProjectM.SerializeBarrier _SerializeBarrier2 = this._SerializeBarrier

		    Unity.Jobs.JobHandle dependency2 = .Dependency

		    _SerializeBarrier2.AddJobHandleForProducer()
		endif
        

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.DirtyTileBoundsManager/ConvertDirtyBoundsToList>()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency4 = .Dependency

		.Clear()
		ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas = this._Datas
		ulong local41 = 0

		while (local41 < _Datas.Length)
		    Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> _ResultDependencies = this._ResultDependencies
		    System.Int64 local43 = local41 * 56
		    local43 += _Datas
		    ulong local45 = 0
		      = local43.
		      = local43.
		      = local43.

		    Unity.Entities.World world = base.World

		    System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		      = local43.

		    [instruction error - managed method being called is null]

		    Unity.Jobs.JobHandle jobHandle3 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.DirtyTileBoundsManager/CheckForDirtyTileBounds_MergeDirtyWorldBoundsJob>()
		    local43. = constant61
		      = local43.

		    MultiHashMapClearAsyncJob`2<ProjectM.Terrain.TerrainChunk,ProjectM.BoundsMinMax> clearAsyncJob = NativeMultiHashMapExtensions.GetClearAsyncJob<ProjectM.Terrain.TerrainChunk, ProjectM.BoundsMinMax>()
		      = local43.

		    Unity.Jobs.JobHandle jobHandle4 = Unity.Jobs.IJobExtensions.Schedule<MultiHashMapClearAsyncJob`2<ProjectM.Terrain.TerrainChunk,ProjectM.BoundsMinMax>>()

		    .Add()
		    ProjectM.DirtyTileBoundsManager/TileTypeData[] _Datas2 = this._Datas
		    local41 += 1
		endwhile
        

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		Unity.Jobs.JobHandle jobHandle5 = Unity.Jobs.JobHandle.CombineDependencies()

		base.set_Dependency()

		Unity.Jobs.JobHandle dependency5 = .Dependency
		this._DirtyWorldBoundsOutputDeps = constant85
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void HandleDoubleEditorFluffDirtying()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<T> nativeArray = .ToArray()

		while (local1 < )
		    System.Int32 0 = 0

		    if (local3 != 4)

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		        Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'RunDoubleFluffDirtying' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local7[0] = componentType

		        Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean = .AddComponentData<ProjectM.RunDoubleFluffDirtying>()
		    endif
            
		    local1 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local18 != 0)
            goto INSN_183B667AF
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_183B667AF:



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void ScheduleMergeDirtyBoundsJobs(ProjectM.DirtyTileBoundsManager/TileTypeData& tileTypeData, Unity.Jobs.JobHandle inputDependency, Unity.Collections.NativeList`1<Unity.Jobs.JobHandle> resultdependencies)
		ulong local5 = 0
		Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.BoundsMinMax> boundsToMergeByChunk = tileTypeData.BoundsToMergeByChunk
		Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> outputBounds = tileTypeData.OutputBounds

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		Unity.Jobs.JobHandle outputDeps = tileTypeData.OutputDeps

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.DirtyTileBoundsManager/CheckForDirtyTileBounds_MergeDirtyWorldBoundsJob>()
		tileTypeData.OutputDeps = constant19
		Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.BoundsMinMax> boundsToMergeByChunk2 = tileTypeData.BoundsToMergeByChunk

		MultiHashMapClearAsyncJob`2<ProjectM.Terrain.TerrainChunk,ProjectM.BoundsMinMax> clearAsyncJob = NativeMultiHashMapExtensions.GetClearAsyncJob<ProjectM.Terrain.TerrainChunk, ProjectM.BoundsMinMax>()
		Unity.Jobs.JobHandle outputDeps2 = tileTypeData.OutputDeps

		Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobExtensions.Schedule<MultiHashMapClearAsyncJob`2<ProjectM.Terrain.TerrainChunk,ProjectM.BoundsMinMax>>()

		resultdependencies.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DirtyTileBoundsManager
	System.Void OnCreateForCompiler()

		base..ctor()
		return



Type: UpdateUserWorldRegionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygon>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygonVertex>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._MapRegionsQuery = constant15

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	System.Void OnDestroy()

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)
		    throw new System.MissingMethodException()
		endif
        
		ulong local3 = 0
		this._MapRegionCache = local3
		this._MapRegionCache.m_Length = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 112 = 112
		ulong local3 = 0

		System.Boolean isCreated = .IsCreated

		if (isCreated == False)

		    System.Int32 int32 = .CalculateEntityCount()
		    ulong local7 = 0
		    System.Int64 local9 = 1
		    System.Int32 4 = 4

		    ..ctor()
		    this._MapRegionCache = local7

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local12 = 0

		    .ScheduleTimeInitialize(this, local7) //(UpdateUserWorldRegionSystem componentSystem, <>c__DisplayClass7_1& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>BuildMapRegionCache_entityQuery = this.<>BuildMapRegionCache_entityQuery
		    ulong local16 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>BuildMapRegionCache_profilerMarker = this.<>BuildMapRegionCache_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache>(local12, <>BuildMapRegionCache_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		    if (constant28 != 0)
                goto INSN_18111FC91
            endif

		    if (local9 == 0)
                goto INSN_18111FB7E
            endif
		    System.UInt32 local23 = local9 - 1

		    INSN_18111FB7E:

		    [instruction error - managed method being called is null]
		endif
        
		Unity.Collections.NativeArray`1<ProjectM.Terrain.UpdateUserWorldRegionSystem/MapRegionCache> _MapRegionCache = this._MapRegionCache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		System.Int32 112 = 112

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateUsersCurrentMapRegions_entityQuery = this.<>UpdateUsersCurrentMapRegions_entityQuery
		ulong local32 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_18111FBFF
        endif
		 += 8

		INSN_18111FBFF:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateUsersCurrentMapRegions_profilerMarker = this.<>UpdateUsersCurrentMapRegions_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant45 != 0)
            goto INSN_18111FC9C
        endif

		[instruction error - managed method being called is null]
		return

		INSN_18111FC91:

		INSN_18111FC9C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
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

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygon>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>BuildMapRegionCache_entityQuery = constant32
		this._MapRegionsQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("BuildMapRegionCache", {'constant43' (constant value of type System.UInt16)}, local17, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>BuildMapRegionCache_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery = ProjectM.Terrain.UpdateUserWorldRegionSystem.<>GetEntityQuery_ForUpdateUsersCurrentMapRegions_From()
		this.<>UpdateUsersCurrentMapRegions_entityQuery = constant45
		this._UserQuery = constant46
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local25 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local25, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateUsersCurrentMapRegions.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant56 = 1
		ulong local29 = 0
		ulong local30 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateUsersCurrentMapRegions", {'constant56' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateUsersCurrentMapRegions_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForBuildMapRegionCache_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygonVertex>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.WorldRegionPolygon>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateUsersCurrentMapRegions_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Terrain.CurrentWorldRegion>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.IsConnected>()
		local8[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.LocalUser>()
		local8[1] = componentType5
		entityQueryDesc.Any = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	static System.Void Initialize$<>c__DisplayClass_BuildMapRegionCache_RunWithoutJobSystem_000001F3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateUsersCurrentMapRegions_RunWithoutJobSystem_000001FC$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



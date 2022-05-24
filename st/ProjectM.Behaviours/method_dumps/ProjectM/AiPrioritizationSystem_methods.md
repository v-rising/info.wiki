Type: AiPrioritizationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.UserActivityGridSystem existingSystem = world.GetExistingSystem<ProjectM.Network.UserActivityGridSystem>()
		this._UserActivityGridSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local7 = 0
		this._AiDebugEnabledAccessor = constant12
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._List = local7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry> GetEntitiesAsync(Unity.Jobs.JobHandle& dependency)

		Unity.Jobs.JobHandle dependency = .Dependency
		il2cppMethodInfo. = constant2
		  = dependency.
		this. = constant2
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	System.Void AddInputJobHandle(Unity.Jobs.JobHandle inputDeps)

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry> GetEntities()
		ulong local1 = 0

		Unity.Jobs.JobHandle dependency = .Dependency

		.Complete()
		this. = constant3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ulong local7 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		System.Int32 aIUpdatesPerFrame = serverHostSettings.AIUpdatesPerFrame

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime
		Unity.Collections.NativeList`1<ProjectM.AiPrioritizationSystem/Entry> _List = this._List
		Unity.Collections.NativeSlice`1<ProjectM.AiPrioritizationSystem/Entry> _Slice = this._Slice

		.Clear()
		ProjectM.Network.UserActivityGridSystem _UserActivityGridSystem = this._UserActivityGridSystem

		ProjectM.Network.UserActivityGrid userActivityGrid = .GetUserActivityGrid()
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> bitMaskGrid = userActivityGrid.BitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = userActivityGrid.UserPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = userActivityGrid.UserEntityFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> controlledEntityFromUserIndex = userActivityGrid.ControlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = userActivityGrid.UserEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = userActivityGrid.ControlledEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 offset = userActivityGrid.Offset
		ulong local27 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Prioritization_entityQuery = this.<>Prioritization_entityQuery
		ulong local35 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Prioritization_profilerMarker = this.<>Prioritization_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization>()
		System.Int64 local41 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant38 != 0)
            goto INSN_180EA4DC2
        endif

		if (local41 == 0)
            goto INSN_180EA4A99
        endif
		System.UInt32 local43 = local41 - 1

		INSN_180EA4A99:

		.WriteToDisplayClass()

		System.Boolean boolean = .HasSingleton<ProjectM.ServerDebugViewData>()

		if (boolean == False)
            goto INSN_180EA4B57
        endif

		ProjectM.ServerDebugViewData singleton = .GetSingleton<ProjectM.ServerDebugViewData>()
		System.Int32 entitiesEnabled = singleton.EntitiesEnabled
		System.Double networkStatsTime = singleton.NetworkStatsTime
		System.Int32 messagesMaxBytesSentPerSecond = singleton.MessagesMaxBytesSentPerSecond
		System.Int32 packetsSentPerSecond = singleton.PacketsSentPerSecond

		.SetSingleton<ProjectM.ServerDebugViewData>()

		INSN_180EA4B57:

		System.Boolean boolean2 = .HasSingleton()

		if (boolean2 == False)
            goto INSN_180EA4B8E
        endif

		.DoDebugOnlyStuff(_List) //(NativeList`1 list)

		INSN_180EA4B8E:

		[instruction error - managed method being called is null]
		ulong local55 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local58 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_180EA4BE3
        endif
		 += 8

		INSN_180EA4BE3:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Sort.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Sort>(local55, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, JobRunWithoutJobSystemDelegate functionPointer)
		local43 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local55) //(IntPtr markerPtr)

		if (constant62 != 0)
            goto INSN_180EA4DCD
        endif

		if (local43 == 0)
            goto INSN_180EA4C5A
        endif
		System.UInt32 local64 = local43 - 1
		local43 = local64
		if ( == 532) local43 = local64

		INSN_180EA4C5A:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AiPrioritization_State> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AiPrioritization_State>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		[instruction error - managed method being called is null]
		ulong local71 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local74 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_180EA4D1B
        endif
		 += 8

		INSN_180EA4D1B:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated>(local71, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, JobRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local71) //(IntPtr markerPtr)

		if (constant79 != 0)
            goto INSN_180EA4DD8
        endif

		.WriteToDisplayClass()

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_180EA4DC2:

		INSN_180EA4DCD:

		INSN_180EA4DD8:



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	System.Void DoDebugOnlyStuff(Unity.Collections.NativeList`1<ProjectM.AiPrioritizationSystem/Entry> list)
		. = 18446744073709551614
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DoDebugOnlyStuff_LambdaJob0_entityQuery = this.<>DoDebugOnlyStuff_LambdaJob0_entityQuery
		ulong local11 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DoDebugOnlyStuff_LambdaJob0_profilerMarker = this.<>DoDebugOnlyStuff_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0>(local7, <>DoDebugOnlyStuff_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant16 != 0)
            goto INSN_180EA3E83
        endif

		[instruction error - managed method being called is null]
		return

		INSN_180EA3E83:



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AiPrioritizationSystem.<>GetEntityQuery_ForPrioritization_From()
		this.<>Prioritization_entityQuery = constant21
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant31 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Prioritization", {'constant31' (constant value of type System.UInt16)}, local10, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Prioritization_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local16 = 0

		jobRunWithoutJobSystemDelegate..ctor(local16, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Sort.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Sort.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Sort.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant41 = 1
		ulong local20 = 0
		ulong local21 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Sort", {'constant41' (constant value of type System.UInt16)}, local20, local21) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Sort_profilerMarker = intPtr2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local25 = 0

		jobRunWithoutJobSystemDelegate3..ctor(local25, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_CreateSliceAndSetUpdated.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate4
		System.Int32 constant51 = 1
		ulong local29 = 0
		ulong local30 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateSliceAndSetUpdated", {'constant51' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateSliceAndSetUpdated_profilerMarker = intPtr3
		System.Int64 local32 = 1
		Unity.Entities.EntityQueryDesc[] local33 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local33[0] = entityQueryDesc
		System.Int64 local36 = 2
		Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiPrioritization_State>()
		local37[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local37[1] = componentType2
		entityQueryDesc.All = local37

		[instruction error - managed method being called is null]
		this.<>DoDebugOnlyStuff_LambdaJob0_entityQuery = constant70
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local43 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local43, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local47 = 0
		ulong local48 = 0
		System.Int32 constant80 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DoDebugOnlyStuff_LambdaJob0", {'constant80' (constant value of type System.UInt16)}, local47, local48) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DoDebugOnlyStuff_LambdaJob0_profilerMarker = intPtr4
		System.Int64 local50 = 1
		Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerDebugViewData>()
		local51[0] = componentType3

		[instruction error - managed method being called is null]
		System.Int64 local54 = 1
		this._SingletonEntityQuery_ServerDebugViewData_1 = constant85
		Unity.Entities.ComponentType[] local55 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerDebugViewData>()
		local55[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerDebugViewData_2 = constant93
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPrioritization_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AiPrioritization_State>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiPrioritization_Data>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDoDebugOnlyStuff_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiPrioritization_State>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	static System.Void Initialize$<>c__DisplayClass_Prioritization_RunWithoutJobSystem_00000079$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	static System.Void Initialize$<>c__DisplayClass_Sort_RunWithoutJobSystem_00000081$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	static System.Void Initialize$<>c__DisplayClass_CreateSliceAndSetUpdated_RunWithoutJobSystem_00000087$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem
	static System.Void Initialize$<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0_RunWithoutJobSystem_0000008E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



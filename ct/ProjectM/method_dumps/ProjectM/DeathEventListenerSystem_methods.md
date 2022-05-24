Type: DeathEventListenerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Scripting.ServerScriptMapper existingSystem = world.GetExistingSystem<ProjectM.Scripting.ServerScriptMapper>()
		this._ScriptMapper = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		ulong local7 = 0
		this._DeathEventQuery = constant18
		System.Int32 10 = 10
		System.Int32 4 = 4

		..ctor(10, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local8 = 0
		this._OnKillCalls = local7
		System.Int32 10 = 10
		System.Int32 4 = 4

		..ctor(10, 4) //(Int32 initialCapacity, Allocator allocator)
		Unity.Entities.EntityQuery _DeathEventQuery = this._DeathEventQuery
		this._OnDeathCalls = local8

		base.RequireForUpdate(_DeathEventQuery) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter
		System.Boolean local7 = isEmptyIgnoreFilter == False

		System.Boolean isEmptyIgnoreFilter2 = .IsEmptyIgnoreFilter
		System.Boolean local10 = isEmptyIgnoreFilter2 == False

		System.Boolean isEmptyIgnoreFilter3 = .IsEmptyIgnoreFilter
		System.Boolean local13 = isEmptyIgnoreFilter3 == False

		if (local7 == False)

		    if (local10 == False)

		        if (local13 != False)
		        endif
                

		        Unity.Collections.NativeArray`1<ProjectM.DeathEvent> nativeArray = .ToComponentDataArray<ProjectM.DeathEvent>()
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator label)
		        ulong local18 = 0
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator label)
		        ProjectM.Scripting.ServerScriptMapper _ScriptMapper = this._ScriptMapper

		        _ScriptMapper.PrepareDependencies(local2, local18) //(EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer)

		        if (local7 != False)

		            Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		            [instruction error - managed method being called is null]

		            base.CompleteDependency()
		            Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		            Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		            .Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		            System.Int64 local31 = 1

		            Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local2) //(IntPtr markerPtr)

		            if (constant42 != 0)
                        goto INSN_182AE92AF
                    endif

		            if (local31 != 0)
		                System.UInt32 local34 = local31 - 1
		            endif
                    

		            [instruction error - managed method being called is null]
		        endif
                

		        if (local10 == False)
                    goto INSN_182AE8FC9
                endif

		        .Clear()
		        Unity.Collections.NativeList`1<ProjectM.DeathEventListenerSystem/OnKillCallResult> _OnKillCalls = this._OnKillCalls

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		        ulong local43 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled == False)
                    goto INSN_182AE8E1C
                endif
		         += 8

		        INSN_182AE8E1C:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(local2, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		        local3 += 1
		        ulong local49 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local2) //(IntPtr markerPtr)

		        if (constant61 != 0)
                    goto INSN_182AE92B9
                endif

		        if (local3 == 0)
                    goto INSN_182AE8EB3
                endif
		        System.Int32 -1 = 4294967295

		        INSN_182AE8EB3:

		        [instruction error - managed method being called is null]

		        System.Int32 length = .Length

		        if (local49 >= length)
                    goto INSN_182AE8FC9
                endif

		        T item = .Item
		          = .
		          = .

		        .CallOnKillFunction()
		        local49 += 1

		        INSN_182AE8FC9:

		        if (local13 == False)
                    goto INSN_182AE91CD
                endif

		        .Clear()

		        [instruction error - managed method being called is null]
		        ulong local67 = 0

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        ulong local70 = 0

		        System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled2 == False)
                    goto INSN_182AE90BC
                endif
		         += 8

		        INSN_182AE90BC:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(local67, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		        local51 += 1
		        ulong local75 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local67) //(IntPtr markerPtr)

		        if (constant87 != 0)
                    goto INSN_182AE92C8
                endif

		        if (local51 == 0)
                    goto INSN_182AE914A
                endif
		        System.Int32 local77 = local51 - 1

		        INSN_182AE914A:

		        [instruction error - managed method being called is null]

		        System.Int32 length2 = .Length

		        if (local75 >= length2)
                    goto INSN_182AE91CD
                endif

		        T item2 = .Item
		          = .

		        .CallOnDeathFunction()
		        local75 += 1

		        INSN_182AE91CD:

		        .FinalizeDependencies()

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        [instruction error - managed method being called is null]

		        Unity.Entities.EntityManager entityManager2 = .EntityManager

		        [instruction error - managed method being called is null]
		        throw new System.MissingMethodException()
		        local77 += 1

		        .Dispose()

		        if (constant103 != 0)
                    goto INSN_182AE92E2
                endif

		        if (local77 == 0)
                    goto INSN_182AE9279
                endif
		        System.Int32 local92 = local77 - 1

		        if ( != 0x43C)
                    goto INSN_182AE9279
                endif

		        INSN_182AE9279:

		        .Dispose()

		        if (constant108 != 0)
                    goto INSN_182AE92ED
                endif
		    endif
            
		    return

		    INSN_182AE92AF:

		    INSN_182AE92B9:
		    throw new System.NullReferenceException()

		    INSN_182AE92C8:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182AE92E2:

		    INSN_182AE92ED:



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GlobalDeathListener>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant31 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant30
		this._GlobalDeathListenerQuery = constant32

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant31' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		System.Int64 local17 = 1
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.OnKillListener>()
		local18[0] = componentType2
		entityQueryDesc2.All = local18

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant52
		this._OnKillListenerQuery = constant53
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local23 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local23, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant63 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant63' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local30 = 1
		Unity.Entities.EntityQueryDesc[] local31 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local31[0] = entityQueryDesc3
		System.Int64 local34 = 1
		Unity.Entities.ComponentType[] local35 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.OnDeathListener>()
		local35[0] = componentType3
		entityQueryDesc3.All = local35

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant82
		this._OnDeathListenerQuery = constant83
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local40 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local40, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local44 = 0
		ulong local45 = 0
		System.Int32 constant93 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant93' (constant value of type System.UInt16)}, local44, local45) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.GlobalDeathListener>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.OnKillListener>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.OnDeathListener>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000008F0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_000008F9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



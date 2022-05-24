Type: CastHistorySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 104 = 104
		System.Int32 104 = 104
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		SingletonAccessor`1<ProjectM.ServerTime> _ServerTimeAccessor = this._ServerTimeAccessor

		System.Double serverTime = ProjectM.AiUtility.GetServerTime(_ServerTimeAccessor) //(SingletonAccessor`1 accessor)

		Unity.Entities.BufferFromEntity`1<ProjectM.CastHistoryBufferElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.CastHistoryBufferElement>()
		  = bufferFromEntity.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local18 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local24 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant34 != 0)
            goto INSN_182943C79
        endif

		if (local24 == 0)
            goto INSN_1829438E0
        endif
		System.UInt32 local26 = local24 - 1

		INSN_1829438E0:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local32 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_18294395B
        endif
		 += 8

		INSN_18294395B:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		local26 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant51 != 0)
            goto INSN_182943C84
        endif

		if (local26 == 0)
            goto INSN_1829439E4
        endif
		System.UInt32 local38 = local26 - 1
		local26 = local38
		if ( == 342) local26 = local38

		INSN_1829439E4:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local41 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local44 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_182943A79
        endif
		 += 8

		INSN_182943A79:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts>(local41, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local26 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local41) //(IntPtr markerPtr)

		if (constant66 != 0)
            goto INSN_182943C8F
        endif

		if (local26 == 0)
            goto INSN_182943AFB
        endif
		System.UInt32 local50 = local26 - 1
		local26 = local50
		if ( == 487) local26 = local50

		INSN_182943AFB:

		.WriteToDisplayClass()

		Unity.Entities.BufferFromEntity`1<ProjectM.CastHistoryBufferElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.CastHistoryBufferElement>()
		  = bufferFromEntity2.

		[instruction error - managed method being called is null]
		ulong local56 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local59 = 0

		System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled4 == False)
            goto INSN_182943BE1
        endif
		 += 8

		INSN_182943BE1:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn>(local56, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst4) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local56) //(IntPtr markerPtr)

		if (constant84 != 0)
            goto INSN_182943C9A
        endif

		.WriteToDisplayClass()
		return

		INSN_182943C79:

		INSN_182943C84:

		INSN_182943C8F:

		INSN_182943C9A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant45' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 1
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local25[0] = componentType2
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob1_entityQuery = constant61
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local30 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local30, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local34 = 0
		ulong local35 = 0
		System.Int32 constant71 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant71' (constant value of type System.UInt16)}, local34, local35) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		if (constant72 == local17)
		endif
        
		System.Int64 local37 = 1
		Unity.Entities.EntityQueryDesc[] local38 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local38[0] = entityQueryDesc3
		System.Int64 local41 = 3
		Unity.Entities.ComponentType[] local42 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastHistoryBufferElement>()
		local42[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastHistoryData>()
		local42[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local42[2] = componentType5
		entityQueryDesc3.All = local42

		[instruction error - managed method being called is null]
		this.<>RemoveOldCasts_entityQuery = constant93
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local49 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local49, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local53 = 0
		ulong local54 = 0
		System.Int32 constant103 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveOldCasts", {'constant103' (constant value of type System.UInt16)}, local53, local54) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveOldCasts_profilerMarker = intPtr3
		System.Int64 local56 = 1
		Unity.Entities.EntityQueryDesc[] local57 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local57[0] = entityQueryDesc4
		System.Int64 local60 = 1
		Unity.Entities.ComponentType[] local61 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeStateChangedEvent>()
		local61[0] = componentType6
		entityQueryDesc4.All = local61

		[instruction error - managed method being called is null]
		this.<>ClearOnReturn_entityQuery = constant119
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local66 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local66, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_ClearOnReturn.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local70 = 0
		ulong local71 = 0
		System.Int32 constant129 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ClearOnReturn", {'constant129' (constant value of type System.UInt16)}, local70, local71) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ClearOnReturn_profilerMarker = intPtr4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveOldCasts_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastHistoryBufferElement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.CastHistoryData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeState>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForClearOnReturn_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeStateChangedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000005A7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000005B0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static System.Void Initialize$<>c__DisplayClass_RemoveOldCasts_RunWithoutJobSystem_000005B9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem
	static System.Void Initialize$<>c__DisplayClass_ClearOnReturn_RunWithoutJobSystem_000005C2$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



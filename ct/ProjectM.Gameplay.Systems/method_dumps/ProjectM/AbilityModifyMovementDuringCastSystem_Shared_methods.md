Type: AbilityModifyMovementDuringCastSystem_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTime = constant13

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[4]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local6[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ModifyMovementDuringCastActive' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local6[1] = componentType2

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'DestroyState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local6[2] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'DestroyData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local6[3] = componentType4

		Unity.Entities.Entity entity = .CreateEntity(local6) //(ComponentType[] types)
		this._ModifyMovementDuringCastActivePrefab = entity
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityInterruptedEvent>()
		local25[0] = componentType5

		[instruction error - managed method being called is null]
		this._InterruptedQuery = constant38
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 96 = 96
		ulong local5 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		endif
        
		ulong local10 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		Unity.Entities.Entity _ModifyMovementDuringCastActivePrefab = this._ModifyMovementDuringCastActivePrefab

		Unity.Collections.NativeArray`1<ProjectM.AbilityInterruptedEvent> nativeArray = .ToComponentDataArray<ProjectM.AbilityInterruptedEvent>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local18 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>InterruptModifyMovementDuringCast_entityQuery = this.<>InterruptModifyMovementDuringCast_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182BEA44F
        endif
		 += 8

		INSN_182BEA44F:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>InterruptModifyMovementDuringCast_profilerMarker = this.<>InterruptModifyMovementDuringCast_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast>(local18, <>InterruptModifyMovementDuringCast_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local28 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local18) //(IntPtr markerPtr)

		if (constant39 != 0)
            goto INSN_182BEA75D
        endif

		if (local28 == 0)
            goto INSN_182BEA4D4
        endif
		System.UInt32 local30 = local28 - 1

		INSN_182BEA4D4:

		[instruction error - managed method being called is null]
		throw new System.MissingMethodException()

		[instruction error - managed method being called is null]
		System.Int32 96 = 96

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local37 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182BEA55A
        endif
		 += 8

		INSN_182BEA55A:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast>()
		local30 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant58 != 0)
            goto INSN_182BEA768
        endif

		if (local30 == 0)
            goto INSN_182BEA5DF
        endif
		System.UInt32 local43 = local30 - 1
		local30 = local43
		if ( == 444) local30 = local43

		INSN_182BEA5DF:

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		ulong local49 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local56 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_182BEA6A2
        endif
		 += 8

		INSN_182BEA6A2:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant78 != 0)
            goto INSN_182BEA773
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return

		INSN_182BEA75D:

		INSN_182BEA768:

		INSN_182BEA773:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyMovementDuringCastActive>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>InterruptModifyMovementDuringCast_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InterruptModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InterruptModifyMovementDuringCast", {'constant42' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InterruptModifyMovementDuringCast_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>InitializeModifyMovementDuringCast_entityQuery = constant61
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_InitializeModifyMovementDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant71 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("InitializeModifyMovementDuringCast", {'constant71' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>InitializeModifyMovementDuringCast_profilerMarker = intPtr2
		System.Int64 local36 = 1
		Unity.Entities.EntityQueryDesc[] local37 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local37[0] = entityQueryDesc3
		System.Int64 local40 = 1
		Unity.Entities.ComponentType[] local41 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyMovementDuringCastActive>()
		local41[0] = componentType3
		entityQueryDesc3.All = local41

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant90
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local46 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local46, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityModifyMovementDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local50 = 0
		ulong local51 = 0
		System.Int32 constant100 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant100' (constant value of type System.UInt16)}, local50, local51) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInterruptModifyMovementDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyMovementDuringCastActive>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForInitializeModifyMovementDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyMovementDuringCastActive>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_InterruptModifyMovementDuringCast_RunWithoutJobSystem_0000012F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_InitializeModifyMovementDuringCast_RunWithoutJobSystem_00000138$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyMovementDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000141$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



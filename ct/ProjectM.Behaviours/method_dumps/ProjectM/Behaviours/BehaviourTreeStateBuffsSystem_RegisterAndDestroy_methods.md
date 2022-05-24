Type: BehaviourTreeStateBuffsSystem_RegisterAndDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local5 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Register_entityQuery = this.<>Register_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Register.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Register_profilerMarker = this.<>Register_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Register>(local8, <>Register_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local18 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant19 != 0)
            goto INSN_1826A7879
        endif

		if (local18 == 0)
            goto INSN_1826A76F6
        endif
		System.UInt32 local20 = local18 - 1

		INSN_1826A76F6:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		.RemoveComponent<ProjectM.Behaviours.RegisterBehaviourTreeStateBuff>(local5) //(EntityQuery entityQuery)
		ulong local24 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local31 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1826A77C4
        endif
		 += 8

		INSN_1826A77C4:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant40 != 0)
            goto INSN_1826A7884
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return

		INSN_1826A7879:

		INSN_1826A7884:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	static System.Boolean BuffShouldExistInState(ProjectM.PrefabGUID buffGuid, ProjectM.Behaviours.GenericEnemyState state, Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer>& buffs)
		System.Int32 local3 = state.value__
		System.Int32 local4 = buffGuid.GuidHash
		ulong local5 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Behaviours.BehaviourTreeStateBuffsBuffer item = .Item

		    if (local3 > item)
		        ProjectM.PrefabGUID local11 = item.BuffGuid

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1826A701C
                endif
		    endif
            
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        
		ulong local14 = 0
		return local14

		INSN_1826A701C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.RegisterBehaviourTreeStateBuff>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>Register_entityQuery = constant32
		this._RegisterQuery = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Register.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Register.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Register.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Register", {'constant43' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Register_profilerMarker = intPtr
		System.Int64 local20 = 1
		Unity.Entities.EntityQueryDesc[] local21 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local21[0] = entityQueryDesc2
		System.Int64 local24 = 1
		Unity.Entities.ComponentType[] local25 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.BehaviourTreeStateChangedEvent>()
		local25[0] = componentType3
		entityQueryDesc2.All = local25

		[instruction error - managed method being called is null]
		this.<>Destroy_entityQuery = constant62
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local30 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local30, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy/ProjectM.Behaviours.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local34 = 0
		ulong local35 = 0
		System.Int32 constant72 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Destroy", {'constant72' (constant value of type System.UInt16)}, local34, local35) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Destroy_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRegister_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Behaviours.RegisterBehaviourTreeStateBuff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	static System.Void Initialize$<>c__DisplayClass_Register_RunWithoutJobSystem_0000050D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreeStateBuffsSystem_RegisterAndDestroy
	static System.Void Initialize$<>c__DisplayClass_Destroy_RunWithoutJobSystem_00000516$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



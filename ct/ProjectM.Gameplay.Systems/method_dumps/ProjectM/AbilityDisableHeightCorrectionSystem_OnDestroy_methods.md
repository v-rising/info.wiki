Type: AbilityDisableHeightCorrectionSystem_OnDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local8 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>RemoveModificationOnDestroy_entityQuery = this.<>RemoveModificationOnDestroy_entityQuery
		ulong local12 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>RemoveModificationOnDestroy_profilerMarker = this.<>RemoveModificationOnDestroy_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy>(local8, <>RemoveModificationOnDestroy_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		if (constant14 != 0)
            goto INSN_182BE895D
        endif

		[instruction error - managed method being called is null]
		return

		INSN_182BE895D:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy.<>GetEntityQuery_ForRemoveModificationOnDestroy_From()
		this.<>RemoveModificationOnDestroy_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy/ProjectM.<>c__DisplayClass_RemoveModificationOnDestroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveModificationOnDestroy", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveModificationOnDestroy_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveModificationOnDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableHeightCorrectionDuringCast>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableHeightCorrectionDuringCastModificationData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_OnDestroy
	static System.Void Initialize$<>c__DisplayClass_RemoveModificationOnDestroy_RunWithoutJobSystem_000001F3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



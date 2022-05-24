Type: Destroy_ReplaceAbilityOnSlotSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ulong local7 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local11 = 0

		.ScheduleTimeInitialize(this, local7) //(Destroy_ReplaceAbilityOnSlotSystem componentSystem, <>c__DisplayClass0_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Destroy_entityQuery = this.<>Destroy_entityQuery
		ulong local15 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Destroy_profilerMarker = this.<>Destroy_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Destroy>(local11, <>Destroy_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local21 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local11) //(IntPtr markerPtr)

		if (constant25 != 0)
            goto INSN_1808D74EE
        endif

		if (local21 == 0)
            goto INSN_1808D728B
        endif
		System.UInt32 local23 = local21 - 1

		INSN_1808D728B:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		ulong local29 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AbilityGroupSlotBuffer>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityGroupSlot>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabGUIDModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.PrefabGUIDModificationBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity3.

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local49 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1808D7439
        endif
		 += 8

		INSN_1808D7439:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant57 != 0)
            goto INSN_1808D74F9
        endif

		.WriteToDisplayClass(local29) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return

		INSN_1808D74EE:

		INSN_1808D74F9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAbilityOnSlotSystem/Initialized>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAbilityOnSlotData>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>Destroy_entityQuery = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Destroy.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant45 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Destroy", {'constant45' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Destroy_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local22[0] = entityQueryDesc2
		System.Int64 local25 = 2
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupSlotModificationDestroy>()
		local26[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityGroupSlotModificationBuffer>()
		local26[1] = componentType5
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		this.<>Update_entityQuery = constant67
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local32 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local32, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 constant77 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Update", {'constant77' (constant value of type System.UInt16)}, local36, local37) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Update_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAbilityOnSlotSystem/Initialized>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAbilityOnSlotData>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdate_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupSlotModificationDestroy>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityGroupSlotModificationBuffer>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem
	static System.Void Initialize$<>c__DisplayClass_Destroy_RunWithoutJobSystem_000004B0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem
	static System.Void Initialize$<>c__DisplayClass_Update_RunWithoutJobSystem_000004B9$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



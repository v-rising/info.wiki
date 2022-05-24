Type: ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 96 = 96
		ulong local3 = 0
		ulong local5 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local6 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local19 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant28 != 0)
            goto INSN_180D0A1FD
        endif

		if (local19 == 0)
            goto INSN_180D0A08B
        endif
		System.UInt32 local21 = local19 - 1

		INSN_180D0A08B:

		[instruction error - managed method being called is null]

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_180D0A138
        endif

		T current = .Current

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared.ClearModifications()

		INSN_180D0A138:
		local21 += 1

		.Dispose()

		if (constant48 != 0)
            goto INSN_180D0A207
        endif

		if (local21 == 0)
            goto INSN_180D0A192
        endif
		System.UInt32 local32 = local21 - 1
		local21 = local32
		if ( == 279) local21 = local32

		INSN_180D0A192:

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()

		.Dispose()

		if (constant56 != 0)
            goto INSN_180D0A212
        endif
		return

		INSN_180D0A1FD:

		INSN_180D0A207:

		INSN_180D0A212:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Destroy
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000D31$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



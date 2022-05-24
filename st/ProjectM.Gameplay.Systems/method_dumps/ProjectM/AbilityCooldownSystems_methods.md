Type: AbilityCooldownSystems


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	System.Void OnCreate()
		ulong local1 = 0

		..ctor(4, 4) //(Int32 initialCapacity, Allocator allocator)
		this._AbilityGroupComboActiveToRemove = local1

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant10
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 96 = 96
		ulong local3 = 0
		System.Int32 88 = 88

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 96 = 96

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateCharges_entityQuery = this.<>UpdateCharges_entityQuery
		ulong local15 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateCharges_profilerMarker = this.<>UpdateCharges_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges>()
		System.Int64 local21 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant31 != 0)
            goto INSN_18121E23B
        endif

		if (local21 == 0)
            goto INSN_18121DF6E
        endif
		System.UInt32 local23 = local21 - 1

		INSN_18121DF6E:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local26 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local29 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_18121DFEC
        endif
		 += 8

		INSN_18121DFEC:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown>(local26, <>UpdateCharges_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local23 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local26) //(IntPtr markerPtr)

		if (constant46 != 0)
            goto INSN_18121E246
        endif

		if (local23 == 0)
            goto INSN_18121E06E
        endif
		System.UInt32 local35 = local23 - 1
		local23 = local35
		if ( == 323) local23 = local35

		INSN_18121E06E:

		[instruction error - managed method being called is null]
		ulong local37 = 0

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)
            goto INSN_18121E0C6
        endif

		ProjectM.ServerTime singleton = .GetSingleton()

		INSN_18121E0C6:

		[instruction error - managed method being called is null]
		System.Int32 88 = 88

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local44 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_18121E12F
        endif
		 += 8

		INSN_18121E12F:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant68 != 0)
            goto INSN_18121E251
        endif

		.WriteToDisplayClass()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18121E21F
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()

		.RemoveComponent<ProjectM.AbilityGroupComboActive>()

		.Clear()

		INSN_18121E21F:
		return

		INSN_18121E23B:

		INSN_18121E246:

		INSN_18121E251:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	System.Void OnCreateForCompiler()

		base..ctor()

		if (constant13 == 0)
		endif
        
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityChargesState>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityChargesData>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>UpdateCharges_entityQuery = constant38
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant48 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateCharges", {'constant48' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateCharges_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.EntityQueryDesc[] local22 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local22[0] = entityQueryDesc2
		System.Int64 local25 = 1
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityBar_Shared>()
		local26[0] = componentType4
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		this.<>UpdateGlobalCooldown_entityQuery = constant67
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant77 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateGlobalCooldown", {'constant77' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateGlobalCooldown_profilerMarker = intPtr2
		System.Int64 local38 = 1
		Unity.Entities.EntityQueryDesc[] local39 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local39[0] = entityQueryDesc3
		System.Int64 local42 = 3
		Unity.Entities.ComponentType[] local43 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupComboActive>()
		local43[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupComboState>()
		local43[1] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupResetComboState>()
		local43[2] = componentType7
		entityQueryDesc3.All = local43

		[instruction error - managed method being called is null]
		this.<>ComboStateReset_entityQuery = constant102
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local50 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local50, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_ComboStateReset.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 constant112 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ComboStateReset", {'constant112' (constant value of type System.UInt16)}, local54, local55) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ComboStateReset_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateCharges_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityChargesState>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityChargesData>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateGlobalCooldown_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityBar_Shared>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForComboStateReset_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupComboActive>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupComboState>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityGroupResetComboState>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	static System.Void Initialize$<>c__DisplayClass_UpdateCharges_RunWithoutJobSystem_000001B6$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	static System.Void Initialize$<>c__DisplayClass_UpdateGlobalCooldown_RunWithoutJobSystem_000001BF$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems
	static System.Void Initialize$<>c__DisplayClass_ComboStateReset_RunWithoutJobSystem_000001C8$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



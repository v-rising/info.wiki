Type: AbilityAllowJumpDuringCastSystem_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local5 = 0
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>AddAllowJumpDuringCast_entityQuery = this.<>AddAllowJumpDuringCast_entityQuery
		ulong local20 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>AddAllowJumpDuringCast_profilerMarker = this.<>AddAllowJumpDuringCast_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast>()
		System.Int64 local26 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant23 != 0)
            goto INSN_181217176
        endif

		if (local26 == 0)
            goto INSN_18121706A
        endif
		System.UInt32 local28 = local26 - 1

		INSN_18121706A:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local35 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1812170E1
        endif
		 += 8

		INSN_1812170E1:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant39 != 0)
            goto INSN_181217181
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_181217176:

		INSN_181217181:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>AddAllowJumpDuringCast_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_AddAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("AddAllowJumpDuringCast", {'constant39' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>AddAllowJumpDuringCast_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastEndedEvent>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>RemoveAllowJumpDuringCast_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityAllowJumpDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveAllowJumpDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant68 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveAllowJumpDuringCast", {'constant68' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveAllowJumpDuringCast_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForAddAllowJumpDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveAllowJumpDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastEndedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_AddAllowJumpDuringCast_RunWithoutJobSystem_00000111$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityAllowJumpDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_RemoveAllowJumpDuringCast_RunWithoutJobSystem_0000011A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



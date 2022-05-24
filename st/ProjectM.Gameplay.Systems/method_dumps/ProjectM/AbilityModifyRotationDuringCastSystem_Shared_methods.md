Type: AbilityModifyRotationDuringCastSystem_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 88 = 88
		System.Int32 88 = 88
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CreateModifyRotationDuringCast_entityQuery = this.<>CreateModifyRotationDuringCast_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CreateModifyRotationDuringCast_profilerMarker = this.<>CreateModifyRotationDuringCast_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast>()
		System.Int64 local25 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant34 == 0)

		    if (local25 != 0)
		        System.UInt32 local27 = local25 - 1
		    endif
            

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		    ulong local33 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast>()
		    local25 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant53 != 0)
                goto INSN_181221D2F
            endif

		    if (local25 == 0)
                goto INSN_181221940
            endif
		    System.UInt32 local44 = local25 - 1

		    INSN_181221940:

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		    ulong local50 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    Unity.Entities.BufferFromEntity`1<ProjectM.Float3ModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Float3ModificationBuffer>()
		      = bufferFromEntity.

		    Unity.Entities.World world = .World

		    ProjectM.CurveCollectionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local65 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_181221A85
            endif
		     += 8

		    INSN_181221A85:
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		    local44 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant81 != 0)
                goto INSN_181221D3A
            endif

		    if (local44 == 0)
                goto INSN_181221B0E
            endif
		    System.UInt32 local71 = local44 - 1
		    local44 = local71
		    if ( == 593) local44 = local71

		    INSN_181221B0E:

		    .WriteToDisplayClass()

		    [instruction error - managed method being called is null]
		    System.Int32 88 = 88

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringCast>()
		    local44 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant97 != 0)
                goto INSN_181221D45
            endif

		    if (local44 == 0)
                goto INSN_181221BF9
            endif
		    System.UInt32 local81 = local44 - 1
		    local44 = local81
		    if ( == 718) local44 = local81

		    INSN_181221BF9:

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 88 = 88

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant113 != 0)
                goto INSN_181221D50
            endif

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_181221D2F:

		INSN_181221D3A:

		INSN_181221D45:

		INSN_181221D50:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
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
		this.<>CreateModifyRotationDuringCast_entityQuery = constant38
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local13 = 0
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant44 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateModifyRotationDuringCast", {'constant44' (constant value of type System.UInt16)}, local13, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateModifyRotationDuringCast_profilerMarker = intPtr
		System.Int64 local17 = 1
		Unity.Entities.EntityQueryDesc[] local18 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local18[0] = entityQueryDesc2
		System.Int64 local21 = 1
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastFinishedEvent>()
		local22[0] = componentType2
		entityQueryDesc2.All = local22

		[instruction error - managed method being called is null]
		this.<>CreateModifyRotationDuringPostCast_entityQuery = constant60
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local27 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local27, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringPostCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant66 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateModifyRotationDuringPostCast", {'constant66' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateModifyRotationDuringPostCast_profilerMarker = intPtr2
		System.Int64 local31 = 1
		Unity.Entities.EntityQueryDesc[] local32 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local32[0] = entityQueryDesc3
		System.Int64 local35 = 2
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ModifyRotation>()
		local36[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local36[1] = componentType4
		entityQueryDesc3.All = local36

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant85
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local42 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local42, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local46 = 0
		ulong local47 = 0
		System.Int32 constant95 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant95' (constant value of type System.UInt16)}, local46, local47) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		System.Int64 local49 = 1
		Unity.Entities.EntityQueryDesc[] local50 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local50[0] = entityQueryDesc4
		System.Int64 local53 = 1
		Unity.Entities.ComponentType[] local54 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local54[0] = componentType5
		entityQueryDesc4.All = local54

		[instruction error - managed method being called is null]
		this.<>RemoveModifyRotationDuringCast_entityQuery = constant111
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local59 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local59, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		ulong local60 = 0
		ulong local61 = 0
		System.Int32 constant117 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveModifyRotationDuringCast", {'constant117' (constant value of type System.UInt16)}, local60, local61) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveModifyRotationDuringCast_profilerMarker = intPtr4
		System.Int64 local63 = 1
		Unity.Entities.EntityQueryDesc[] local64 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc5 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc5..ctor()
		local64[0] = entityQueryDesc5
		System.Int64 local67 = 1
		Unity.Entities.ComponentType[] local68 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityPostCastEndedEvent>()
		local68[0] = componentType6
		entityQueryDesc5.All = local68

		[instruction error - managed method being called is null]
		this.<>RemoveModifyRotationDuringPostCast_entityQuery = constant133
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local73 = 0

		jobChunkRunWithoutJobSystemDelegate6..ctor(local73, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_RemoveModifyRotationDuringPostCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local74 = 0
		ulong local75 = 0
		System.Int32 constant139 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveModifyRotationDuringPostCast", {'constant139' (constant value of type System.UInt16)}, local74, local75) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveModifyRotationDuringPostCast_profilerMarker = intPtr5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateModifyRotationDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateModifyRotationDuringPostCast_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ModifyRotation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveModifyRotationDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveModifyRotationDuringPostCast_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_000000ED$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



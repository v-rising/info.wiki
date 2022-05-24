Type: EntityMetadataSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Gameplay.EntityMetadataSystem/Metadata> get_ActiveMetadatas()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	System.Void OnCreate()

		if (constant1 == 0)
		endif
        
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(0x2710, 4) //(Int32 capacity, Allocator allocator)
		this._ActiveMetadatas = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,ProjectM.Gameplay.EntityMetadataSystem/Metadata> _ActiveMetadatas = this._ActiveMetadatas

		System.Int32 int32 = .CalculateEntityCount()

		if (int32 > 0)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local8 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    ulong local12 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled != False)
		         += 8
		    endif
            
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(local8, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		    System.Int64 local18 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local8) //(IntPtr markerPtr)

		    if (constant21 != 0)
                goto INSN_1808D9C23
            endif

		    if (local18 == 0)
                goto INSN_1808D98B0
            endif
		    System.UInt32 local20 = local18 - 1

		    INSN_1808D98B0:

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'EntityMetadata' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'EntitySpawnedMetadata' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		    ulong local32 = 0

		    ..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		    .AddComponent(<>OnUpdate_LambdaJob0_entityQuery, local32) //(EntityQuery entityQuery, ComponentTypes componentTypes)
		endif
        

		System.Int32 int322 = .CalculateEntityCount()

		if (int322 <= 0)
            goto INSN_1808D9C07
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities
		ulong local39 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob1_entityQuery = this.<>OnUpdate_LambdaJob1_entityQuery
		ulong local43 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1808D9A75
        endif
		 += 8

		INSN_1808D9A75:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob1_profilerMarker = this.<>OnUpdate_LambdaJob1_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1>(local39, <>OnUpdate_LambdaJob1_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local39) //(IntPtr markerPtr)

		if (constant49 != 0)
            goto INSN_1808D9C2E
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'EntityMetadata' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'EntitySpawnedMetadata' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		ulong local61 = 0

		..ctor(componentType3, componentType4) //(ComponentType a, ComponentType b)

		.AddComponent(<>OnUpdate_LambdaJob1_entityQuery, local61) //(EntityQuery entityQuery, ComponentTypes componentTypes)

		INSN_1808D9C07:
		return

		INSN_1808D9C23:

		INSN_1808D9C2E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Gameplay.EntityMetadataSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant11
		this._QueryWithoutSceneTag = constant12
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant22 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant22' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Gameplay.EntityMetadataSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant24
		this._QueryWithSceneTag = constant25
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant35 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant35' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.SceneTag>()
		local7[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisabledWaitingForTransform>()
		local7[1] = componentType4
		entityQueryDesc.None = local7
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SceneTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisabledWaitingForTransform>()
		local8[0] = componentType4
		entityQueryDesc.None = local8
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F63$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000F6C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



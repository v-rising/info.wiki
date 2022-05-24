Type: DeadSequenceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local7 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ulong local12 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    T singleton = .GetSingleton()
		endif
        
		ulong local19 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		if (_Initialized != False)
            goto INSN_182AE750C
        endif

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize(this, local19) //(DeadSequenceSystem componentSystem, <>c__DisplayClass4_1& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local31 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_182AE73D6
        endif
		 += 8

		INSN_182AE73D6:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local37 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant47 != 0)
            goto INSN_182AE7766
        endif

		if (local37 == 0)
            goto INSN_182AE745B
        endif
		System.UInt32 local39 = local37 - 1

		INSN_182AE745B:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager
		System.Int64 local43 = 2
		Unity.Entities.ComponentType[] local44 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RagdollDriven>()
		local44[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()
		local44[1] = componentType2

		[instruction error - managed method being called is null]

		.RemoveComponent<ProjectM.RagdollDriven>()

		INSN_182AE750C:

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local52 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182AE755C
        endif
		 += 8

		INSN_182AE755C:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		local39 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant73 != 0)
            goto INSN_182AE7793
        endif

		if (local39 == 0)
            goto INSN_182AE75E5
        endif
		System.UInt32 local58 = local39 - 1
		local39 = local58
		if ( == 540) local39 = local58

		INSN_182AE75E5:

		.WriteToDisplayClass(local19) //(<>c__DisplayClass4_1& displayClass)

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local63 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_182AE764A
        endif
		 += 8

		INSN_182AE764A:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(local7, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local39 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant88 != 0)
            goto INSN_182AE779D
        endif

		if (local39 == 0)
            goto INSN_182AE76CF
        endif
		System.UInt32 local69 = local39 - 1
		local39 = local69
		if ( == 670) local39 = local69

		INSN_182AE76CF:

		[instruction error - managed method being called is null]

		.Dispose()

		if (constant95 != 0)
            goto INSN_182AE77A8
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_182AE7766:
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182AE7793:

		INSN_182AE779D:

		INSN_182AE77A8:



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	static System.Void DestroyDeathSequences(ProjectM.DeadSequence& deadSequence, EntityCommandBufferSafe commandBuffer)

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)

		    ProjectM.Shared.DestroyUtility.Destroy()
		    ulong local8 = 0
		    deadSequence.DeathSequenceState = local8
		endif
        

		System.Boolean isEmpty2 = .IsEmpty

		if (isEmpty2 != False)
            goto INSN_182AE6A87
        endif

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local15 = 0
		deadSequence.AdditionalDeathSequenceState = local15

		INSN_182AE6A87:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.DeadSequenceSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant14
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant24 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant24' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.DeadSequenceSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local17 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local17, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local21 = 0
		ulong local22 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant36' (constant value of type System.UInt16)}, local21, local22) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local24 = 1
		Unity.Entities.EntityQueryDesc[] local25 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local25[0] = entityQueryDesc
		System.Int64 local28 = 1
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DeadSequence>()
		local29[0] = componentType
		entityQueryDesc.All = local29
		System.Int64 local31 = 1
		Unity.Entities.ComponentType[] local32 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local32[0] = componentType2
		entityQueryDesc.None = local32

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant61
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local37 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local37, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.DeadSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local41 = 0
		ulong local42 = 0
		System.Int32 constant71 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant71' (constant value of type System.UInt16)}, local41, local42) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hybrid.HybridModelUser>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DeadSequence>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Dead>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.DeadSequence>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Dead>()
		local6[0] = componentType2
		entityQueryDesc.None = local6

		[instruction error - managed method being called is null]
		componentSystem. = constant32
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000089E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000008A7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeadSequenceSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_000008B0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



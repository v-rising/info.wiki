Type: VBloodSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._eventList = local1

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		System.Collections.Generic.HashSet`1<ProjectM.PrefabGUID> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.PrefabGUID>()

		hashSet..ctor()
		this.AllVBloods = hashSet

		Unity.Entities.World world2 = base.World

		ProjectM.ProgressionDependencySystem existingSystem2 = world2.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local3 = 0
		ulong local4 = 0
		ulong local7 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<T> nativeArray = .ToArray()
		System.Collections.Generic.HashSet`1<ProjectM.PrefabGUID> allVBloods = this.AllVBloods

		if ( == local4)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local15 = 0

		    .ScheduleTimeInitialize()

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(local15, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local15) //(IntPtr markerPtr)

		    if (constant33 != 0)
                goto INSN_18290A8B3
            endif

		    if (local23 != 0)
		        System.UInt32 local25 = local23 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		endif
        
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities2 = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>ConsumeBloodJob_entityQuery = this.<>ConsumeBloodJob_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>ConsumeBloodJob_profilerMarker = this.<>ConsumeBloodJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob>()
		local4 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant50 != 0)
            goto INSN_18290A8BE
        endif

		if (local4 == 0)
            goto INSN_18290A737
        endif
		System.Int32 -1 = 4294967295

		INSN_18290A737:

		.WriteToDisplayClass()
		throw new System.MissingMethodException()

		local9.Clear()

		[instruction error - managed method being called is null]
		ulong local43 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(local43, <>ConsumeBloodJob_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local43) //(IntPtr markerPtr)

		if (constant68 != 0)
            goto INSN_18290A8C9
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_18290A8B3:

		INSN_18290A8BE:

		INSN_18290A8C9:



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	static System.Void UnlockProgression(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.ProgressionUtility/UpdateUnlockedJobData progressionJobData, ProjectM.PrefabGUID vBloodUnit, Unity.Entities.Entity userEntity, EntityCommandBufferSafe commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping, Unity.Entities.Entity progressionEntity, System.Boolean logOnDuplicate)
		. = 18446744073709551614
		System.Int32 local9 = vBloodUnit.GuidHash
		ulong local10 = 0
		ulong local12 = 0

		System.Boolean boolean = ProjectM.ProgressionUtility.HasUnlockedProgression()

		if (boolean == False)

		    System.Boolean boolean2 = .TryGetValue(local9, local10) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_18290B38C
            endif

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		    if (boolean3 == False)
                goto INSN_18290B38C
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>()

		    System.Int32 int32 = .Add(local9) //(T elem)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()

		    System.Boolean boolean4 = .HasComponent<ProjectM.VBloodUnlockTechBuffer>(local10) //(Entity entity)

		    if (boolean4 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.VBloodUnlockTechBuffer> buffer2 = .GetBuffer<ProjectM.VBloodUnlockTechBuffer>()

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean5 = .MoveNext()

		        if (boolean5 != False)

		            ProjectM.VBloodUnlockTechBuffer current = .Current
		            ProjectM.PrefabGUID local28 = current.Guid
		            ProjectM.PrefabGUID local29 = current.Guid

		            System.Int32 int322 = .Add(local29) //(T elem)
		            System.Int32 local32 = local28.GuidHash

		            Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()
		        endif
                

		        .Dispose()

		        if (local34 != 0)
                    goto INSN_18290B3A7
                endif
		    endif
            

		    ProjectM.ProgressionUtility.UpdateUnlockedBuffers()

		    System.Boolean boolean6 = .TryGetValue(local9, local10) //(TKey key, TValue& item)

		    if (boolean6 == False)
                goto INSN_18290B38C
            endif

		    Unity.Entities.Entity entity3 = .CreateEntity()

		    .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		    [instruction error - managed method being called is null]
		else

		    if ( != local10)

		        System.String string = System.String.Format("User: {0}:{1} tried to unlock vblood unit: {2} although it was already unlocked!", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    return

		    INSN_18290B3A7:



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	System.Void AddConsumedEvent(ProjectM.VBloodConsumed e)

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.VBloodSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant14
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 constant20 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant20' (constant value of type System.UInt16)}, local7, local8) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local10[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Blood>()
		local13[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local13[1] = componentType2
		entityQueryDesc.All = local13

		[instruction error - managed method being called is null]
		this.<>ConsumeBloodJob_entityQuery = constant44
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local19 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local19, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_ConsumeBloodJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local20 = 0
		ulong local21 = 0
		System.Int32 constant50 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("ConsumeBloodJob", {'constant50' (constant value of type System.UInt16)}, local20, local21) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>ConsumeBloodJob_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local23 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local23[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local26 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClaimVBloodEvent>()
		local26[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local26[1] = componentType4
		entityQueryDesc2.All = local26

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob2_entityQuery = constant74
		this._ClaimVBloodEvents = constant75
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local32 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local32, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant81 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant81' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.VBloodConsumeSource>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Hideable>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PlayerCharacter>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForConsumeBloodJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Blood>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ControlledBy>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ClaimVBloodEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



Type: UnlockProgressionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.ProgressionDependencySystem existingSystem3 = world3.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.CurveCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollectionSystem = existingSystem4
		ulong local13 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		Unity.Entities.EntityQuery _Query = this._Query
		this._EntitiesToUpdateProgressionBufferFor = local13

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 112 = 112

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local12 = 0

		.ScheduleTimeInitialize(this, local2) //(UnlockProgressionSystem componentSystem, <>c__DisplayClass8_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CheckProgression_entityQuery = this.<>CheckProgression_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CheckProgression_profilerMarker = this.<>CheckProgression_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression>(local12, <>CheckProgression_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local20 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		if (constant26 == 0)

		    if (local20 != 0)
		        System.UInt32 local23 = local20 - 1
		    endif
            

		    [instruction error - managed method being called is null]
		    ulong local26 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(local2, local26) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_18478D188
            endif

		    local2.Clear()

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Int32 112 = 112

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression>()
		    local20 += 1
		    ulong local40 = 0

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant56 != 0)
                goto INSN_18478D1B0
            endif

		    if (local20 == 0)
                goto INSN_18478CF70
            endif
		    System.UInt32 local42 = local20 - 1

		    INSN_18478CF70:

		    .WriteToDisplayClass(local2) //(<>c__DisplayClass8_0& displayClass)

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression>()
		      = local42.
		      = local42.
		      = local42.
		      = local42.
		      = local42.
		      = local42.
		      = local42.

		    if ( != 378)
                goto INSN_18478CFB2
            endif
		      = local42.
		      = local42.

		    Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedProgressionElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.UnlockedProgressionElement>()
		      = bufferFromEntity.

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    ulong local54 = 0

		    System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		    if (jobCompilerEnabled == False)
                goto INSN_18478D0CF
            endif
		     += 8

		    INSN_18478D0CF:
		    Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant79 != 0)
                goto INSN_18478D1BB
            endif

		    .WriteToDisplayClass(local2) //(<>c__DisplayClass8_0& displayClass)

		    local40.Clear()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity()

		    INSN_18478D188:
		    return
		    throw new System.NullReferenceException()
		endif
        

		INSN_18478D1B0:

		INSN_18478D1BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	System.Void FetchProgressionPointsCost(ProjectM.UI.ProgressionTree progressionTree, ProjectM.PrefabGUID prefabGUID, System.Int32& cost, System.Int32& levelRequirement, ProjectM.PrefabGUID& requirement)
		System.Int32 local7 = prefabGUID.GuidHash
		ulong local10 = 0
		ProjectM.UI.ProgressionUnlockLevelArray progressionUnlockList = progressionTree.ProgressionUnlockList

		System.Collections.Generic.IEnumerator`1<ProjectM.UI.ProgressionUnlockDataArray> enumerator = progressionUnlockList.GetEnumerator()

		if (enumerator != 0)

		    if (local10 < local14)
		        local10 += local10

		        if (local10 == local14)
                    goto INSN_18478C30E
                endif
		        local10 += 1
		    endif
            
		      = enumerator.
		      = enumerator.

		    System.Collections.Generic.IEnumerator`1<ProjectM.UI.ProgressionUnlockDataArray> enumerator2 = enumerator.GetEnumerator()

		    if (enumerator2 == 0)
                goto INSN_18478C34D
            endif

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (enumerator2 != 0)
		    endwhile
            
		    goto INSN_18478C490
            

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()

		    if (boolean == False)
                goto INSN_18478C328
            endif
		    ulong local25 = 0

		    [instruction error - managed method being called is null]

		    INSN_18478C30E:
		    local25 += local25
		    boolean += constant18

		    INSN_18478C328:
		    ulong local26 = 0

		    [instruction error - managed method being called is null]
		    local8. = boolean
		    local10 += 1

		    INSN_18478C34D:
		    local10 += 1

		    if (enumerator2 == 0)
                goto INSN_18478C3A9
            endif
		    ulong local30 = 0

		    INSN_18478C3A9:

		    if (local8 != 0)
                goto INSN_18478C496
            endif

		    if (local10 == 0)
                goto INSN_18478C3D7
            endif
		    System.Int32 -1 = 4294967295

		    if (local30 != 188)
                goto INSN_18478C3CA
            endif

		    INSN_18478C3CA:

		    INSN_18478C3D7:
		    local10 += 1
		endwhile
        
		goto INSN_18478C4AA
        
		local31 += 1

		if (enumerator == 0)
            goto INSN_18478C422
        endif

		INSN_18478C422:

		if (local9 != 0)
            goto INSN_18478C4B0
        endif

		if (local31 == 0)
            goto INSN_18478C43F
        endif
		System.Int32 local34 = local31 - 1

		if ( == 188)
            goto INSN_18478C46C
        endif

		INSN_18478C43F:
		ulong local35 = 0

		[instruction error - managed method being called is null]

		INSN_18478C46C:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18478C490:
		throw new System.NullReferenceException()

		INSN_18478C496:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18478C4AA:
		throw new System.NullReferenceException()

		INSN_18478C4B0:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ProgressionTree>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>CheckProgression_entityQuery = constant36
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_CheckProgression.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local14 = 0
		ulong local15 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CheckProgression", {'constant42' (constant value of type System.UInt16)}, local14, local15) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CheckProgression_profilerMarker = intPtr
		System.Int64 local17 = 1
		Unity.Entities.EntityQueryDesc[] local18 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local18[0] = entityQueryDesc2
		System.Int64 local21 = 2
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.PurchaseProgressionUnlock>()
		local22[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local22[1] = componentType4
		entityQueryDesc2.All = local22

		[instruction error - managed method being called is null]
		this.<>PurchaseProgression_entityQuery = constant64
		this._Query = constant65
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local28 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local28, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_PurchaseProgression.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local29 = 0
		ulong local30 = 0
		System.Int32 constant71 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PurchaseProgression", {'constant71' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PurchaseProgression_profilerMarker = intPtr2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local34 = 0

		jobRunWithoutJobSystemDelegate..ctor(local34, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UnlockProgressionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		ulong local38 = 0
		ulong local39 = 0
		System.Int32 constant81 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant81' (constant value of type System.UInt16)}, local38, local39) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCheckProgression_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.UI.ProgressionTree>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPurchaseProgression_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.PurchaseProgressionUnlock>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockProgressionSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_00000F8A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



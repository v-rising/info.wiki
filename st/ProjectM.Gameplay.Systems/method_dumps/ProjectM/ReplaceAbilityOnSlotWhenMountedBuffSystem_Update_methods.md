Type: ReplaceAbilityOnSlotWhenMountedBuffSystem_Update


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	System.Void AddToRemove(ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData& data)

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem existingSystem = world.GetExistingSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = existingSystem
		ulong local4 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local5 = 0
		this._ToAdd = local4
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ToRemove = local5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local4 = 0
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)
		Unity.Collections.NativeList`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData> _ToAdd = this._ToAdd
		Unity.Collections.NativeList`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData> _ToRemove = this._ToRemove

		.Clear()

		.Clear()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local28 = 1
		ulong local29 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant31 != 0)
            goto INSN_180D0B1A4
        endif

		if (local28 == 0)
            goto INSN_180D0AF89
        endif
		System.UInt32 local31 = local28 - 1

		INSN_180D0AF89:

		[instruction error - managed method being called is null]

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_180D0B038
        endif

		T current = .Current

		.ApplyModifications()

		INSN_180D0B038:
		local31 += 1

		.Dispose()

		if (constant52 != 0)
            goto INSN_180D0B1AF
        endif

		if (local31 == 0)
            goto INSN_180D0B092
        endif
		System.UInt32 local39 = local31 - 1
		local31 = local39
		if ( == 340) local31 = local39

		INSN_180D0B092:

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_180D0B129
        endif

		T current2 = .Current

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared.ClearModifications()

		INSN_180D0B129:

		.Dispose()

		if (constant72 != 0)
            goto INSN_180D0B1BA
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_180D0B1A4:

		INSN_180D0B1AF:

		INSN_180D0B1BA:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	System.Void ApplyModifications(ProjectM.ReplaceAbilityOnSlotWhenMountedBuff_Shared/ToModifyData& data, EntityCommandBufferSafe ecb, ProjectM.ModificationStructure& modificationStruct)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity targetEntity = data.TargetEntity

		System.Boolean boolean = EntityManagerExtensions.TryGetBuffer<ProjectM.AbilityGroupSlotBuffer>(entityManager, targetEntity, local4) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement> buffer = .GetBuffer<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement>()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement> buffer2 = .GetBuffer<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        T current = .Current
		          = .

		        System.Int32 length = .Length

		        if ( < length)

		            T item = .Item
		              = .

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityGroupSlot>()

		            if (boolean3 != False)

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.PrefabGUIDModificationBuffer> buffer3 = .GetBuffer<ProjectM.PrefabGUIDModificationBuffer>()
		                Unity.Entities.Entity targetEntity2 = data.TargetEntity
		                Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		                ProjectM.ModificationId modificationId = .ApplyModification()
		                System.Int32 local39 = modificationId.Id

		                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                .SetComponentData<ProjectM.AbilityGroupSlot>()

		                .AddComponent<ProjectM.AbilityGroupSlot/DirtyTag>()

		                System.Int32 int32 = .Add(local39) //(T elem)
		            endif
                    

		            .Dispose()

		            if (local44 != 0)
                        goto INSN_180D0A907
                    endif
		        endif
                
		        return

		        INSN_180D0A907:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant32
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant42 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant42' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffElement>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ReplaceAbilityOnSlotWhenMountedBuffModificationElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotWhenMountedBuffSystem_Update
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000D22$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



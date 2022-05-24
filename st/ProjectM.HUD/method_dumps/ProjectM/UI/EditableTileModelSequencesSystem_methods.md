Type: EditableTileModelSequencesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		ulong local2 = 0
		this._ToCreate = local1
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ToDestroy = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	System.Void OnUpdate()
		Unity.Collections.NativeQueue`1<ProjectM.UI.EditableTileModelSequencesSystem/CreateData> _ToCreate = this._ToCreate
		Unity.Collections.NativeQueue`1<ProjectM.UI.EditableTileModelSequencesSystem/DestroyData> _ToDestroy = this._ToDestroy

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local28 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant30 != 0)
            goto INSN_181260404
        endif

		.WriteToDisplayClass()

		.DoStructuralChanges()
		return
		throw new System.NullReferenceException()

		INSN_181260404:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	static System.Void UpdateEditTarget(Unity.Entities.Entity tileModelEntity, ProjectM.EditableTileModel& editableTileModel, ProjectM.EditableTileModel_Client& clientData, Unity.Entities.Entity effectTarget, System.Boolean isDismantling, System.Boolean isEditing, System.Boolean isHovered, System.Boolean isRepairing, ProjectM.UI.EditableTileModelSequencesSystem/JobParams& jobParams)
		ulong local9 = 0
		ulong local10 = 0

		System.Boolean boolean = .HasComponent(effectTarget) //(Entity entity)

		System.Boolean boolean2 = ProjectM.UI.EditableTileModelSequencesSystem.EffectExists()

		if (boolean2 != False)

		    .Enqueue()

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean3 = .TryGetValue()

		        if (boolean3 != False)
		            ulong local19 = 0

		            .Enqueue(isEmpty) //(T value)
		        endif
                

		        System.Boolean boolean4 = editableTileModel.TryGetSyncedEntity(effectTarget) //(Entity& entity)

		        if (boolean4 == False)
                    goto INSN_1812608E5
                endif
		        ulong local22 = 0

		        [instruction error - managed method being called is null]
		        ulong local23 = 0

		        [instruction error - managed method being called is null]

		        if (boolean4 == False)
                    goto INSN_181260838
                endif

		        UnityEngine.Debug.LogError("Trying to create an EditableTileModel Sequence but synced editor entity to be set in CharacterEntity slot does not exist!") //(Object message)

		        INSN_181260838:

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 == False)
                    goto INSN_181260944
                endif

		        [instruction error - managed method being called is null]

		        System.Boolean boolean5 = .TryGetValue(isEmpty2, local23) //(TKey key, TValue& item)

		        if (boolean5 == False)
                    goto INSN_181260944
                endif

		        .Enqueue(isEmpty2) //(T value)

		        INSN_1812608E5:

		        System.Boolean boolean6 = ProjectM.UI.EditableTileModelSequencesSystem.EffectExists()

		        if (boolean6 == False)
                    goto INSN_181260944
                endif

		        .Enqueue()

		        INSN_181260944:

		        System.Boolean boolean7 = editableTileModel.TryGetSyncedEntity()

		        if (boolean7 == False)
                    goto INSN_181260A5E
                endif
		        ulong local36 = 0

		        [instruction error - managed method being called is null]
		        ulong local37 = 0

		        [instruction error - managed method being called is null]

		        if (boolean7 == False)
                    goto INSN_1812609B1
                endif

		        UnityEngine.Debug.LogError("Trying to create an EditableTileModel Sequence but editor entity to be set in CharacterEntity slot does not exist!") //(Object message)

		        INSN_1812609B1:

		        System.Boolean isEmpty3 = .IsEmpty

		        if (isEmpty3 == False)
                    goto INSN_181260ABD
                endif

		        [instruction error - managed method being called is null]

		        System.Boolean boolean8 = .TryGetValue(isEmpty3, local37) //(TKey key, TValue& item)

		        if (boolean8 == False)
                    goto INSN_181260ABD
                endif

		        .Enqueue(isEmpty3) //(T value)

		        INSN_181260A5E:

		        System.Boolean boolean9 = ProjectM.UI.EditableTileModelSequencesSystem.EffectExists()

		        if (boolean9 == False)
                    goto INSN_181260ABD
                endif

		        .Enqueue()

		        INSN_181260ABD:

		        System.Boolean boolean10 = ProjectM.UI.EditableTileModelSequencesSystem.EffectExists()

		        if (boolean10 == False)
                    goto INSN_181260BF1
                endif

		        .Enqueue()

		        System.Boolean isEmpty4 = .IsEmpty

		        if (isEmpty4 == False)
                    goto INSN_181260BF1
                endif

		        if (constant83 == 0)
                    goto INSN_181260B5A
                endif

		        if (constant83 == 0)
                    goto INSN_181260B54
                endif

		        if (constant83 != 0)
                    goto INSN_181260B5A
                endif

		        INSN_181260B54:

		        INSN_181260B5A:
		        ProjectM.SequenceGUID hoveredCanBeEditedSequence = clientData.HoveredCanBeEditedSequence

		        [instruction error - managed method being called is null]
		        System.Int32 local58 = hoveredCanBeEditedSequence.GuidHash

		        System.Boolean boolean11 = .TryGetValue()

		        if (boolean11 == False)
                    goto INSN_181260BF1
                endif
		        ulong local60 = 0

		        .Enqueue(local58) //(T value)

		        INSN_181260BF1:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	static System.Boolean EffectExists(ProjectM.SequenceState& sequenceState, ProjectM.UI.EditableTileModelSequencesSystem/JobParams& jobParams)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> getPrefabGuid = jobParams.GetPrefabGuid
		Unity.Entities.LookupCache m_Cache = jobParams.GetPrefabGuid.m_Cache

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
		    return boolean
		endif
        
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> getDestroyTag = jobParams.GetDestroyTag
		Unity.Entities.LookupCache m_Cache2 = jobParams.GetDestroyTag.m_Cache

		System.Boolean boolean2 = .HasComponent()
		System.Boolean local8 = boolean2 == False
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	System.Void DestroyEffect(ProjectM.SequenceState& sequenceState)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local6 = 0
		sequenceState.Id = local6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	System.Void DoStructuralChanges()
		ulong local1 = 0
		ulong local2 = 0

		System.Boolean boolean = .TryDequeue(local1) //(T& item)

		if (boolean != False)
		    ulong local4 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.EditableTileModel_Client componentData = this.GetComponentData<ProjectM.EditableTileModel_Client>(local4) //(Entity entity)

		    if (local1 != 0)

		        if (local1 != 0)

		            if (local1 != 0)

		                if (local1 == 1)
		                    ulong local11 = 0

		                    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                    ProjectM.EditableTileModel componentData2 = this.GetComponentData<ProjectM.EditableTileModel>(local11) //(Entity entity)

		                    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                    ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		                      = fixedString64.

		                    ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		                    ulong local25 = 0

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer = this.GetBuffer<ProjectM.AbilityGroupSlotBuffer>(local25) //(Entity entity)

		                    System.Int32 length = this.Length

		                    if (length > 0)

		                        T item = this.Item
		                        ulong local30 = 0
		                          = .

		                        System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		                        if (isSlotEntityInitialized != False)

		                            T item2 = .Item
		                              = .

		                            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		                            ulong local37 = 0

		                            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                            ProjectM.AbilityGroupSlot componentData3 = this.GetComponentData<ProjectM.AbilityGroupSlot>(local37) //(Entity entity)

		                            [instruction error - managed method being called is null]

		                            if (componentData3 != 0)

		                                Unity.Entities.Entity syncedEntityOrNull2 = this.GetSyncedEntityOrNull()
		                            endif
                                    
		                            local2 += 1

		                            System.Int32 length2 = .Length
		                        endif
                                

		                        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                        System.Boolean boolean2 = this.HasComponent<ProjectM.AbilityStateBuffer>(local2) //(Entity entity)

		                        if (boolean2 == False)
                                    goto INSN_18125F6C9
                                endif
		                        ulong local49 = 0

		                        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                        Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer2 = this.GetBuffer<ProjectM.AbilityStateBuffer>(local49) //(Entity entity)

		                        T item3 = this.Item
		                          = .

		                        System.Boolean boolean3 = .TryGetSyncedEntity(local49) //(Entity& entity)

		                        if (boolean3 == False)
                                    goto INSN_18125F6C9
                                endif
		                        ulong local56 = 0

		                        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                        System.Boolean boolean4 = this.HasComponent<ProjectM.AbilityCastTimeData>(local56) //(Entity entity)

		                        if (boolean4 == False)
                                    goto INSN_18125F6C9
                                endif
		                        ulong local59 = 0

		                        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                        ProjectM.AbilityCastTimeData componentData4 = this.GetComponentData<ProjectM.AbilityCastTimeData>(local59) //(Entity entity)

		                        INSN_18125F6C9:

		                        Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                        Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		                          = fixedString642.

		                        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		                    else
		                        ulong local70 = 0

		                        Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                        ProjectM.EditableTileModel componentData5 = this.GetComponentData<ProjectM.EditableTileModel>(local70) //(Entity entity)

		                        Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                        ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()

		                        Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                        Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		                          = fixedString643.

		                        ProjectM.SequenceStateExtensions.SetBlackboardInput<Unity.Entities.Entity>()
		                        ulong local84 = 0

		                        Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                        Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> buffer3 = this.GetBuffer<ProjectM.AbilityGroupSlotBuffer>(local84) //(Entity entity)

		                        System.Int32 length3 = this.Length

		                        if (length3 > 0)

		                            T item4 = this.Item
		                            ulong local89 = 0
		                              = .

		                            System.Boolean isSlotEntityInitialized2 = .IsSlotEntityInitialized

		                            if (isSlotEntityInitialized2 != False)

		                                T item5 = .Item
		                                  = .

		                                Unity.Entities.Entity syncedEntityOrNull3 = .GetSyncedEntityOrNull()
		                                ulong local96 = 0

		                                Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                                ProjectM.AbilityGroupSlot componentData6 = this.GetComponentData<ProjectM.AbilityGroupSlot>(local96) //(Entity entity)

		                                [instruction error - managed method being called is null]

		                                if (componentData6 != 0)

		                                    Unity.Entities.Entity syncedEntityOrNull4 = this.GetSyncedEntityOrNull()
		                                endif
                                        
		                                local2 += 1

		                                System.Int32 length4 = .Length
		                            endif
                                    

		                            Unity.Entities.EntityManager entityManager17 = base.EntityManager

		                            System.Boolean boolean5 = this.HasComponent<ProjectM.AbilityStateBuffer>(local2) //(Entity entity)

		                            if (boolean5 != False)
		                                ulong local108 = 0

		                                Unity.Entities.EntityManager entityManager18 = base.EntityManager

		                                Unity.Entities.DynamicBuffer`1<ProjectM.AbilityStateBuffer> buffer4 = this.GetBuffer<ProjectM.AbilityStateBuffer>(local108) //(Entity entity)

		                                T item6 = this.Item
		                                  = .

		                                System.Boolean boolean6 = .TryGetSyncedEntity(local108) //(Entity& entity)

		                                if (boolean6 != False)
		                                    ulong local115 = 0

		                                    Unity.Entities.EntityManager entityManager19 = base.EntityManager

		                                    System.Boolean boolean7 = this.HasComponent<ProjectM.AbilityCastTimeData>(local115) //(Entity entity)

		                                    if (boolean7 != False)

		                                        Unity.Entities.EntityManager entityManager20 = base.EntityManager
		                                    endif
                                            

		                                    Unity.Entities.EntityManager entityManager21 = base.EntityManager

		                                    ProjectM.SequenceState sequenceState3 = ProjectM.SequenceUtility.PlaySequence()
		                                else

		                                    Unity.Entities.EntityManager entityManager22 = base.EntityManager

		                                    ProjectM.SequenceState sequenceState4 = ProjectM.SequenceUtility.PlaySequence()
		                                endif
                                        

		                                Unity.Entities.EntityManager entityManager23 = base.EntityManager

		                                this.SetComponentData<ProjectM.EditableTileModel_Client>()

		                                System.Boolean boolean8 = .TryDequeue(local1) //(T& item)

		                                if (boolean8 == False)
		                                endif
                                        

		                                System.Boolean boolean9 = .TryDequeue(local1) //(T& item)

		                                if (boolean9 == False)
                                            goto INSN_18125FCED
                                        endif
		                                ulong local130 = 0

		                                Unity.Entities.EntityManager entityManager24 = base.EntityManager

		                                ProjectM.UI.EditableTileModelSequencesSystem/DestroyData componentData7 = this.GetComponentData<ProjectM.EditableTileModel_Client>(local130) //(Entity entity)
		                                  = componentData7.
		                                  = componentData7.
		                                  = componentData7.
		                                  = componentData7.

		                                if (this == 0)
                                            goto INSN_18125FC54
                                        endif

		                                if (this == 0)
                                            goto INSN_18125FC30
                                        endif

		                                if (this == 0)
                                            goto INSN_18125FC0C
                                        endif

		                                if (this != 1)
                                            goto INSN_18125FC76
                                        endif
		                                ulong local133 = 0

		                                Unity.Entities.EntityManager entityManager25 = base.EntityManager
		                                ulong local136 = 0

		                                ProjectM.Shared.DestroyUtility.Destroy(entityManager25, local133, local136) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		                                INSN_18125FC0C:
		                                ulong local138 = 0

		                                Unity.Entities.EntityManager entityManager26 = base.EntityManager
		                                ulong local141 = 0

		                                ProjectM.Shared.DestroyUtility.Destroy(entityManager26, local138, local141) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		                                INSN_18125FC30:
		                                ulong local143 = 0

		                                Unity.Entities.EntityManager entityManager27 = base.EntityManager
		                                ulong local146 = 0

		                                ProjectM.Shared.DestroyUtility.Destroy(entityManager27, local143, local146) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		                                INSN_18125FC54:
		                                ulong local148 = 0

		                                Unity.Entities.EntityManager entityManager28 = base.EntityManager
		                                ulong local151 = 0

		                                ProjectM.Shared.DestroyUtility.Destroy(entityManager28, local148, local151) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		                                INSN_18125FC76:
		                                ulong local153 = 0

		                                Unity.Entities.EntityManager entityManager29 = base.EntityManager

		                                this.SetComponentData<ProjectM.EditableTileModel_Client>(local153, local151) //(Entity entity, T componentData)

		                                System.Boolean boolean10 = .TryDequeue(local153) //(T& item)

		                                if (boolean10 != False)
                                            goto INSN_18125FB83
                                        endif

		                                INSN_18125FCED:
		                                return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.EditableTileModel>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EditableTileModel_Client>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.EditableTileModelSequencesSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.EditableTileModel>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EditableTileModel_Client>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.EditableTileModelSequencesSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000064B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



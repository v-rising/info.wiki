Type: <>c__DisplayClass_Update


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotModificationBuffer>& slotModifications)
		ulong local3 = 0
		ulong local5 = 0

		System.Int32 length = slotModifications.Length

		if (length > 0)

		    T item = slotModifications.Item
		      = .
		      = .

		    System.Boolean boolean = this.HasComponent()

		    if (boolean == False)
                goto INSN_18064EAA4
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = this.Item

		    System.Int32 length2 = this.Length

		    ProjectM.AbilityGroupSlotBuffer item3 = this.Item
		    ulong local12 = 0

		    System.Boolean isSlotEntityInitialized = this.IsSlotEntityInitialized

		    if (isSlotEntityInitialized == False)
                goto INSN_18064EAA4
            endif

		    ProjectM.AbilityGroupSlotBuffer item4 = this.Item

		    System.Boolean boolean2 = .HasComponent(local12) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_18064EAA4
            endif

		    System.Boolean boolean3 = .HasComponent(local12) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_18064EAA4
            endif
		    local5 += 1

		    System.Int32 length3 = slotModifications.Length
		endif
        
		ulong local20 = 0

		System.Int32 length4 = slotModifications.Length

		if (length4 <= 0)
            goto INSN_18064EA7B
        endif

		T item5 = slotModifications.Item
		  = .
		  = .

		[instruction error - managed method being called is null]

		if (item5 == 0)
            goto INSN_18064EA2F
        endif

		Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		T item7 = .Item
		  = .

		T item8 = .Item
		  = .
		  = .

		Unity.Entities.DynamicBuffer`1<T> item9 = .Item
		  = item9.
		  = item9.
		  = item9.
		  = item9.
		  = item9.
		  = item9.
		  = item9.
		  = item9.
		  = item9.
		  = item9.

		System.Boolean isCasting = .IsCasting()

		if (isCasting == False)
            goto INSN_18064E83E
        endif

		[instruction error - managed method being called is null]

		if (isCasting != False)
            goto INSN_18064EA3F
        endif

		INSN_18064E83E:

		System.Boolean boolean4 = .CheckConditionGroup()

		if (boolean4 == False)
            goto INSN_18064EA3F
        endif

		ProjectM.ModificationId modificationId = .ApplyModification()

		Unity.Entities.DynamicBuffer`1<T> item10 = .Item
		ulong local43 = 0

		ProjectM.ModificationId modificationId2 = .ApplyModification()

		slotModifications.set_Item(local20, local43) //(Int32 index, T value)
		ulong local45 = 0

		.AddComponent<ProjectM.AbilityGroupSlot/DirtyTag>(local5, local45) //(Entity e, T component)

		.set_Item(local5, local45) //(Entity entity, T value)

		INSN_18064EA2F:

		[instruction error - managed method being called is null]

		if (item5 == 0)
            goto INSN_18064EA42
        endif

		INSN_18064EA3F:
		ulong local47 = 0

		INSN_18064EA42:
		local20 += 1

		System.Int32 length5 = slotModifications.Length

		if (local47 == 0)
            goto INSN_18064EA94
        endif

		INSN_18064EA7B:
		ulong local49 = 0

		.AddComponent<ProjectM.ReplaceAbilityOnSlotSystem/Initialized>(entity, local49) //(Entity e, T component)

		INSN_18064EA94:

		INSN_18064EAA4:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ReadFromDisplayClass(ProjectM.ReplaceAbilityOnSlotSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlots = displayClass.getAbilityGroupSlots
		  = displayClass.
		this.getAbilityGroupSlots = getAbilityGroupSlots
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = displayClass.getAbilityGroupSlot
		this.getAbilityGroupSlot = getAbilityGroupSlot
		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabGUIDModificationBuffer> getGroupModifications = displayClass.getGroupModifications
		this.getAbilityGroupSlot.m_Cache = m_Cache
		  = displayClass.
		this.getGroupModifications = getGroupModifications
		this. = m_Cache
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		this.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		this.modificationStruct.ModificationReferences = modificationReferences
		  = displayClass.
		this.getBoolModifications = getBoolModifications
		this. = modificationReferences
		this.commandBuffer = constant3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void WriteToDisplayClass(ProjectM.ReplaceAbilityOnSlotSystem/<>c__DisplayClass10_0& displayClass)
		  = this.
		displayClass.getAbilityGroupSlots = constant1
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = this.getAbilityGroupSlot
		displayClass.getAbilityGroupSlot = getAbilityGroupSlot
		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabGUIDModificationBuffer> getGroupModifications = this.getGroupModifications
		displayClass.getAbilityGroupSlot.m_Cache = m_Cache
		  = this.
		displayClass.getGroupModifications = getGroupModifications
		displayClass. = m_Cache
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = this.getBoolModifications
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		  = this.
		displayClass.getBoolModifications = getBoolModifications
		displayClass. = modificationReferences
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ScheduleTimeInitialize(ProjectM.ReplaceAbilityOnSlotSystem componentSystem, ProjectM.ReplaceAbilityOnSlotSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ReplaceAbilityOnSlotSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot/DirtyTag> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityGroupSlot/DirtyTag>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_DirtyTag_0 = constant13
		this._ComponentDataFromEntity_DirtyTag_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_1 = constant15
		this._ComponentDataFromEntity_AbilityBar_Shared_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update/ProjectM.RunWithoutJobSystem_0000049F$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update <>c__DisplayClass_Update = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update>()
		return



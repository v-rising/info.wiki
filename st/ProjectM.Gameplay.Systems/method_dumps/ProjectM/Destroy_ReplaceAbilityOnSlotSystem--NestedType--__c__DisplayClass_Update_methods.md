Type: <>c__DisplayClass_Update


	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotModificationBuffer>& slotModifications)
		ulong local3 = 0
		ulong local5 = 0

		System.Int32 length = slotModifications.Length

		if (length > 0)

		    T item = slotModifications.Item
		      = .
		      = .

		    System.Boolean boolean = this.HasComponent()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        ProjectM.AbilityGroupSlotBuffer item3 = .Item
		        System.Int32 version = item3.GroupSlotEntity._Entity.Version

		        System.Boolean isSlotEntityInitialized = .IsSlotEntityInitialized

		        if (isSlotEntityInitialized == False)
                    goto INSN_180530739
                endif
		    endif
            
		    local5 += 1

		    System.Int32 length2 = slotModifications.Length
		endif
        

		System.Int32 length3 = slotModifications.Length

		if (length3 <= 0)
            goto INSN_18053071F
        endif

		T item4 = slotModifications.Item
		  = .
		  = .

		[instruction error - managed method being called is null]

		if (item4 != 0)
            goto INSN_1805306DC
        endif

		System.Boolean boolean2 = this.HasComponent()

		if (boolean2 == False)
            goto INSN_1805306DC
        endif

		Unity.Entities.DynamicBuffer`1<T> item5 = this.Item

		T item6 = .Item
		ulong local23 = 0
		  = .

		System.Boolean isSlotEntityInitialized2 = .IsSlotEntityInitialized

		if (isSlotEntityInitialized2 == False)
            goto INSN_1805306DC
        endif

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
            goto INSN_1805305F3
        endif

		[instruction error - managed method being called is null]

		if (isCasting != False)
            goto INSN_1805306EC
        endif

		INSN_1805305F3:

		System.Boolean boolean3 = .RemoveModification()

		Unity.Entities.DynamicBuffer`1<T> item10 = .Item

		System.Boolean boolean4 = .RemoveModification()
		ulong local40 = 0

		slotModifications.set_Item()

		.AddComponent<ProjectM.AbilityGroupSlot/DirtyTag>()

		.set_Item()

		INSN_1805306DC:

		[instruction error - managed method being called is null]

		if (item4 != 0)
            goto INSN_1805306EF
        endif

		INSN_1805306EC:
		ulong local43 = 0

		INSN_1805306EF:
		local5 += 1

		System.Int32 length4 = slotModifications.Length

		if (local43 == 0)
            goto INSN_180530731
        endif

		INSN_18053071F:

		.DestroyEntity(entity) //(Entity e)

		INSN_180530731:

		INSN_180530739:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ReadFromDisplayClass(ProjectM.Destroy_ReplaceAbilityOnSlotSystem/<>c__DisplayClass0_0& displayClass)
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
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = displayClass.getBoolModifications
		this.getBoolModifications = getBoolModifications
		this. = m_Cache
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void WriteToDisplayClass(ProjectM.Destroy_ReplaceAbilityOnSlotSystem/<>c__DisplayClass0_0& displayClass)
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
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> getBoolModifications = this.getBoolModifications
		displayClass.getBoolModifications = getBoolModifications
		displayClass. = m_Cache
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update/LambdaParameterValueProviders/Runtimes& runtimes)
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

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	System.Void ScheduleTimeInitialize(ProjectM.Destroy_ReplaceAbilityOnSlotSystem componentSystem, ProjectM.Destroy_ReplaceAbilityOnSlotSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Destroy_ReplaceAbilityOnSlotSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant10
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update/ProjectM.RunWithoutJobSystem_000004B9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update <>c__DisplayClass_Update = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Destroy_ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Update>()
		return



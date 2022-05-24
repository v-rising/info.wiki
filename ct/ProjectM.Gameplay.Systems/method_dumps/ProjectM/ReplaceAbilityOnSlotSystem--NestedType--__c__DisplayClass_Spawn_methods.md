Type: <>c__DisplayClass_Spawn


	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EntityOwner& entityOwner, ProjectM.Buff& buff, ProjectM.ReplaceAbilityOnSlotData& replaceData, Unity.Entities.DynamicBuffer`1<ProjectM.ReplaceAbilityOnSlotBuff>& replacements)
		ulong local6 = 0

		Unity.Entities.Entity entity = this.CreateEntity()

		Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotModificationBuffer> dynamicBuffer = .AddBuffer<ProjectM.AbilityGroupSlotModificationBuffer>()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    if ( != 0)

		        if ( == 1)
		        endif
                

		        if (constant32 != 0xFFFFFFFFFFFFFFFF)
                    goto INSN_181B1172C
                endif

		        System.Boolean boolean = .HasComponent()

		        if (boolean == False)
                    goto INSN_181B11725
                endif

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        ulong local16 = 0

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_181B1171E
                endif

		        T item3 = .Item
		          = .

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 == False)
                    goto INSN_181B1164E
                endif

		        T item4 = .Item
		          = .

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item4 != 0)
                    goto INSN_181B1171B
                endif

		        INSN_181B1164E:

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_181B116E8
                endif

		        Unity.Entities.DynamicBuffer`1<T> item5 = .Item
		        ulong local25 = 0

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_181B116E8
                endif

		        T item6 = .Item
		        ulong local28 = 0

		        [instruction error - managed method being called is null]

		        if (item6 != 0)
                    goto INSN_181B11711
                endif
		        local25 += 1

		        System.Int32 length4 = .Length

		        INSN_181B116E8:
		        local16 += 1

		        System.Int32 length5 = .Length

		        if (local16 >= length5)
                    goto INSN_181B1171E
                endif

		        INSN_181B11711:

		        INSN_181B1171B:

		        INSN_181B1171E:

		        INSN_181B11725:

		        INSN_181B1172C:
		        ulong local31 = 0
		          = local31.

		        this.AppendToBuffer<ProjectM.AbilityGroupSlotModificationBuffer>(entity, local28) //(Entity e, T element)
		         += 1

		        System.Int32 length6 = .Length
		    endif
            
		    ulong local35 = 0

		    this.AddComponent<ProjectM.ReplaceAbilityOnSlotSystem/Initialized>(entity, local35) //(Entity e, T component)
		      = length.

		    this.SetComponent<ProjectM.ReplaceAbilityOnSlotData>()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ReadFromDisplayClass(ProjectM.ReplaceAbilityOnSlotSystem/<>c__DisplayClass10_0& displayClass)
		  = displayClass.
		this.commandBuffer = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlots = displayClass.getAbilityGroupSlots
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
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void WriteToDisplayClass(ProjectM.ReplaceAbilityOnSlotSystem/<>c__DisplayClass10_0& displayClass)
		  = this.
		displayClass.commandBuffer = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> getAbilityGroupSlots = this.getAbilityGroupSlots
		displayClass.getAbilityGroupSlots = getAbilityGroupSlots
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getAbilityGroupSlot.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityGroupSlot> getAbilityGroupSlot = this.getAbilityGroupSlot
		displayClass.getAbilityGroupSlot = getAbilityGroupSlot
		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabGUIDModificationBuffer> getGroupModifications = this.getGroupModifications
		displayClass.getAbilityGroupSlot.m_Cache = m_Cache
		  = this.
		displayClass.getGroupModifications = getGroupModifications
		displayClass. = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Buff> runtime_buff = runtimes.runtime_buff
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.ReplaceAbilityOnSlotBuff> runtime_replacements = runtimes.runtime_replacements
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.ReplaceAbilityOnSlotData replaceAbilityOnSlotData = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	System.Void ScheduleTimeInitialize(ProjectM.ReplaceAbilityOnSlotSystem componentSystem, ProjectM.ReplaceAbilityOnSlotSystem/<>c__DisplayClass10_0& displayClass)

		this.ScheduleTimeInitialize(componentSystem) //(ReplaceAbilityOnSlotSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn/ProjectM.RunWithoutJobSystem_00000496$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn <>c__DisplayClass_Spawn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ReplaceAbilityOnSlotSystem/ProjectM.<>c__DisplayClass_Spawn>()
		return



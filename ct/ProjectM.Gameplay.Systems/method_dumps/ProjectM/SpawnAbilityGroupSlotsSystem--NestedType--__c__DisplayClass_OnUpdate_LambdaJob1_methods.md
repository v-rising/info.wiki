Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityGroupSlot& groupSlot)
		  = groupSlot.
		ulong local3 = 0

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item = .Item
		    System.Int32 slotId = groupSlot.SlotId

		    System.Int32 length = .Length

		    if (slotId < length)

		        T item2 = .Item
		          = .

		        [instruction error - managed method being called is null]
		          = .

		        .set_Item()
		    else

		        UnityEngine.Debug.LogError("The AbilityGroupSlotBuffer didn't have enough allocated slots for this AbilityGroupSlot! Shouldn't happen.") //(Object message)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.SpawnAbilityGroupSlotsSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityGroupSlotBuffer> groupSlotBufferFromEntity = displayClass.groupSlotBufferFromEntity
		  = displayClass.
		this.groupSlotBufferFromEntity = groupSlotBufferFromEntity
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.SpawnAbilityGroupSlotsSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.groupSlotBufferFromEntity = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityGroupSlot abilityGroupSlot = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.SpawnAbilityGroupSlotsSystem componentSystem, ProjectM.SpawnAbilityGroupSlotsSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnAbilityGroupSlotsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000002CB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return



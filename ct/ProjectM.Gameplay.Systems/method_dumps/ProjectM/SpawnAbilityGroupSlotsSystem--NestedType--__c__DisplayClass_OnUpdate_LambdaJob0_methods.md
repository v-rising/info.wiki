Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer> groupSlotBuffer, ProjectM.AbilityBarInitializationState& initState)

		if (constant1 == 0)
		    Unity.Entities.Entity abilityGroupSlotPrefab = this.abilityGroupSlotPrefab

		    ProjectM.AbilityUtilitiesServer.SpawnInitialAbilityGroupSlots()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SpawnAbilityGroupSlotsSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.Entity abilityGroupSlotPrefab = displayClass.abilityGroupSlotPrefab
		this.abilityGroupSlotPrefab = abilityGroupSlotPrefab
		this.spawnCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SpawnAbilityGroupSlotsSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.Entity abilityGroupSlotPrefab = this.abilityGroupSlotPrefab
		displayClass.abilityGroupSlotPrefab = abilityGroupSlotPrefab
		displayClass.spawnCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AbilityBarInitializationState abilityBarInitializationState = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SpawnAbilityGroupSlotsSystem componentSystem, ProjectM.SpawnAbilityGroupSlotsSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnAbilityGroupSlotsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000002C2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnAbilityGroupSlotsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



Type: <>c__DisplayClass_SetWasDisabled


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitCompositionSpawner& compositionSpawner)

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)
		compositionSpawner.WasDisabled = boolean
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	System.Void ReadFromDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	System.Void WriteToDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UnitCompositionSpawner unitCompositionSpawner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	System.Void ScheduleTimeInitialize(ProjectM.UnitCompositionSpawnerSystem componentSystem, ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnitCompositionSpawnerSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Disabled_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled/ProjectM.RunWithoutJobSystem_00000AD3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled <>c__DisplayClass_SetWasDisabled = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SetWasDisabled>()
		return



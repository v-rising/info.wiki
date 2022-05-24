Type: <>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PrefabGUID& prefabGuid)

		this.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/<>c__DisplayClass1_0& displayClass)
		this.activeMetadatas = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	System.Void WriteToDisplayClass(ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.activeMetadatas = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem componentSystem, ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetupEntityMetadataOnLoadSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad/ProjectM.Gameplay.RunWithoutJobSystem_00000F7B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad <>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.SetupEntityMetadataOnLoadSystem/ProjectM.Gameplay.<>c__DisplayClass_SetupEntityMetadataOnPersistenceLoad>()
		return



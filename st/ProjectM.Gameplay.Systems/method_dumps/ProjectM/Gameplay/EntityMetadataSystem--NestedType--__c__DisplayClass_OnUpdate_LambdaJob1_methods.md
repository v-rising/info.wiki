Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, System.Int32 entityInQueryIndex, ProjectM.PrefabGUID& prefabGuid)

		this.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.EntityMetadataSystem/<>c__DisplayClass8_0& displayClass)
		this.activeEntities = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Gameplay.EntityMetadataSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.activeEntities = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    System.Int32 int32 = .For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.EntityMetadataSystem componentSystem, ProjectM.Gameplay.EntityMetadataSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(EntityMetadataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Gameplay.RunWithoutJobSystem_00000F6C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.EntityMetadataSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return



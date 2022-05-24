Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RegisterPrefab& registerPrefab)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)

		    this.DestroyEntity(entity) //(Entity e)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CleanupInvalidRegisterPrefabRequests/<>c__DisplayClass0_0& displayClass)
		this.ecb = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CleanupInvalidRegisterPrefabRequests/<>c__DisplayClass0_0& displayClass)
		displayClass.ecb = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RegisterPrefab registerPrefab = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CleanupInvalidRegisterPrefabRequests componentSystem, ProjectM.CleanupInvalidRegisterPrefabRequests/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CleanupInvalidRegisterPrefabRequests componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000BAE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CleanupInvalidRegisterPrefabRequests/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(ProjectM.SpawnRegion& spawnRegion)
		spawnRegion.LastRespawnAttempt = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.SpawnRegion spawnRegion = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(spawnRegion) //(SpawnRegion& spawnRegion)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.RespawnAiEventSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(RespawnAiEventSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.RunWithoutJobSystem_0000174A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RespawnAiEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return



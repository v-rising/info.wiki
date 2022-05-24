Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.LifeTime& lifeTime, ProjectM.SpawnRandomLifeTime& randomLifeTime)
		System.Single maxDuration = randomLifeTime.MaxDuration
		this.random = constant1
		lifeTime.Duration = maxDuration
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RandomLifeTimeSystem_Spawn/<>c__DisplayClass0_0& displayClass)
		this.random = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RandomLifeTimeSystem_Spawn/<>c__DisplayClass0_0& displayClass)
		displayClass.random = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.LifeTime lifeTime = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpawnRandomLifeTime spawnRandomLifeTime = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(lifeTime, spawnRandomLifeTime) //(LifeTime& lifeTime, SpawnRandomLifeTime& randomLifeTime)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RandomLifeTimeSystem_Spawn componentSystem, ProjectM.RandomLifeTimeSystem_Spawn/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RandomLifeTimeSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000410$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RandomLifeTimeSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



Type: <>c__DisplayClass_OnUpdate_LambdaJob19


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19
	System.Void OriginalLambdaBody(ProjectM.MinionMaster& minionMaster)
		minionMaster.MinionSpawnsThisFrame = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.MinionMaster minionMaster = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(minionMaster) //(MinionMaster& minionMaster)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000013B3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19 <>c__DisplayClass_OnUpdate_LambdaJob19 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob19>()
		return



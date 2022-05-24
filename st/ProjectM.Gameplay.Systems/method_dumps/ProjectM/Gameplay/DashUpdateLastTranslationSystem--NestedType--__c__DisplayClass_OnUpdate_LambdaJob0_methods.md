Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.LastTranslation& lastTranslation, Unity.Transforms.Translation& translation)
		  = translation.
		lastTranslation. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.LastTranslation lastTranslation = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(lastTranslation, translation) //(LastTranslation& lastTranslation, Translation& translation)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.DashUpdateLastTranslationSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(DashUpdateLastTranslationSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.RunWithoutJobSystem_00000FC8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.DashUpdateLastTranslationSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



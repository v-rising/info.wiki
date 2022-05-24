Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Hybrid.HybridModelSeed& hybridModelSeed)

		if (hybridModelSeed.HasSetSeed == False)
		    ulong local3 = 0

		    System.Int32 int32 = UnityEngine.Random.Range(local3, 256) //(Int32 minInclusive, Int32 maxExclusive)
		    hybridModelSeed.Seed = int32
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Hybrid.HybridModelSeed hybridModelSeed = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(hybridModelSeed) //(HybridModelSeed& hybridModelSeed)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.HybridModelSeed_Spawn componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(HybridModelSeed_Spawn componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.HybridModelSeed_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



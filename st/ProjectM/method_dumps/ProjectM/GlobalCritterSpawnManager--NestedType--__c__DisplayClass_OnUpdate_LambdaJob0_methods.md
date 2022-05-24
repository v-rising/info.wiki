Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.CritterGroup& critterGroup)

		if (critterGroup.IsTemporary != False)

		    this.Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.GlobalCritterSpawnManager/<>c__DisplayClass18_0& displayClass)
		this.activeSpawns = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.GlobalCritterSpawnManager/<>c__DisplayClass18_0& displayClass)
		displayClass.activeSpawns = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.CritterGroup critterGroup = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.GlobalCritterSpawnManager componentSystem, ProjectM.GlobalCritterSpawnManager/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GlobalCritterSpawnManager componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000450$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GlobalCritterSpawnManager/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



Type: <>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.PrefabGUID& prefabGUID)

		System.Boolean boolean = this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass76_0& displayClass)
		this.unlockedBlueprints = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass76_0& displayClass)
		displayClass.unlockedBlueprints = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.PrefabGUID prefabGUID = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuildMenuMapper componentSystem, ProjectM.UI.BuildMenuMapper/<>c__DisplayClass76_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuildMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass76_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_000005CE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0 <>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob0>()
		return



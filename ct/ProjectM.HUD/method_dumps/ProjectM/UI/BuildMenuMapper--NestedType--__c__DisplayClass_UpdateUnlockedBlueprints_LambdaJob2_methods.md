Type: <>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	System.Void OriginalLambdaBody(ProjectM.BlueprintData& blueprintData, Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionDependencyElement>& dependencyBuffer)

		if (blueprintData.IsStartBlueprint != False)
		    ulong local3 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.ProgressionDependencyElement item = .Item
		        ProjectM.PrefabGUID local8 = item.PrefabGuid

		        System.Boolean boolean = this.Add(local8) //(T item)
		        local3 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass76_0& displayClass)
		this.unlockedBlueprints = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass76_0& displayClass)
		displayClass.unlockedBlueprints = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.BlueprintData blueprintData = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuildMenuMapper componentSystem, ProjectM.UI.BuildMenuMapper/<>c__DisplayClass76_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuildMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass76_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2/ProjectM.UI.RunWithoutJobSystem_000005E0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2 <>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateUnlockedBlueprints_LambdaJob2>()
		return



Type: <>c__DisplayClass_BlueprintDismantleSequences


	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DismantleDestroyData& destroyData)

		if (destroyData.WasDismantled != False)
		    ProjectM.SequenceState dismantleSequenceInstance = destroyData.DismantleSequenceInstance

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        this.Add()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	System.Void ReadFromDisplayClass(ProjectM.BlueprintDestroySystem/<>c__DisplayClass2_0& displayClass)
		this.dismantleSequences = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	System.Void WriteToDisplayClass(ProjectM.BlueprintDestroySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.dismantleSequences = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DismantleDestroyData dismantleDestroyData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	System.Void ScheduleTimeInitialize(ProjectM.BlueprintDestroySystem componentSystem, ProjectM.BlueprintDestroySystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BlueprintDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences/ProjectM.RunWithoutJobSystem_00000481$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences <>c__DisplayClass_BlueprintDismantleSequences = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BlueprintDestroySystem/ProjectM.<>c__DisplayClass_BlueprintDismantleSequences>()
		return



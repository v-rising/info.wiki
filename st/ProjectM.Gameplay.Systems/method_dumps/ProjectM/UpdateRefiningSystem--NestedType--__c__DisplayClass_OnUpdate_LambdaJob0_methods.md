Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Refinementstation& station, Unity.Transforms.Translation& translation)
		  = translation.
		  = station.

		this.set_Item()
		  = translation.

		this.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0& displayClass)
		  = displayClass.
		this.getTranslation = constant1
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0& displayClass)
		  = this.
		displayClass.getTranslation = constant1
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Refinementstation refinementstation = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UpdateRefiningSystem componentSystem, ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateRefiningSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000CF5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



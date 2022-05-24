Type: <>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)

		System.Int32 length = this.Length

		T item = .Item

		[instruction error - managed method being called is null]

		if (item != 0)

		    this.RemoveAtSwapBack(length) //(Int32 index)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AiPrioritizationSystem/<>c__DisplayClass17_0& displayClass)
		this.list = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AiPrioritizationSystem/<>c__DisplayClass17_0& displayClass)
		displayClass.list = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AiPrioritizationSystem componentSystem, ProjectM.AiPrioritizationSystem/<>c__DisplayClass17_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass17_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0/ProjectM.RunWithoutJobSystem_0000008E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0 <>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_DoDebugOnlyStuff_LambdaJob0>()
		return



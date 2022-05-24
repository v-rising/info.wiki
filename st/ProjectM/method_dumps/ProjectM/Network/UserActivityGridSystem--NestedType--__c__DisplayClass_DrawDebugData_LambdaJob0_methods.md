Type: <>c__DisplayClass_DrawDebugData_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Transforms.Translation& translation)



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Transforms.Translation translation = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.UserActivityGridSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(UserActivityGridSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0 <>c__DisplayClass_DrawDebugData_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.UserActivityGridSystem/ProjectM.Network.<>c__DisplayClass_DrawDebugData_LambdaJob0>()
		return



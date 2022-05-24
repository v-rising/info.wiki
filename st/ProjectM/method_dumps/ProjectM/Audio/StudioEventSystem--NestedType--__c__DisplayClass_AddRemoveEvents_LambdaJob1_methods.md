Type: <>c__DisplayClass_AddRemoveEvents_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Audio.StudioEventInstance& audioEventInstance)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Audio.StudioEventInstance studioEventInstance = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(studioEventInstance) //(StudioEventInstance& audioEventInstance)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Audio.StudioEventSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(StudioEventSystem componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1 <>c__DisplayClass_AddRemoveEvents_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_AddRemoveEvents_LambdaJob1>()
		return



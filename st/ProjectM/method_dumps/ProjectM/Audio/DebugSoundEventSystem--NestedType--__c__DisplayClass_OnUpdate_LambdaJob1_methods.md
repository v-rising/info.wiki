Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.Audio.StudioListener& studioListener, Unity.Transforms.Rotation& rotation)



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Audio.StudioListener studioListener = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Audio.DebugSoundEventSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(DebugSoundEventSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return



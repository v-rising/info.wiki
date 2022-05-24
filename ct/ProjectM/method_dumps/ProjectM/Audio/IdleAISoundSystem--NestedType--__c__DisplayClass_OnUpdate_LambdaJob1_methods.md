Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity& entity, ProjectM.Audio.UninitializedAISound& uninitializedAISound)

		this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> removeUninitialized = displayClass.removeUninitialized
		this.removeUninitialized = removeUninitialized
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.removeUninitialized = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Audio.UninitializedAISound uninitializedAISound = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Audio.IdleAISoundSystem componentSystem, ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(IdleAISoundSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Audio.RunWithoutJobSystem_000027F5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return



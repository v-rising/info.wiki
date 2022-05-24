Type: <>c__DisplayClass_IdleAISound_OnAggro


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Audio.IdleAISound& idleAISound, Unity.Entities.DynamicBuffer`1<ProjectM.Audio.IdleAISoundBuffer>& idleAISoundBuffer, ProjectM.AggroConsumer& aggroConsumer)

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity()

		    if (boolean2 != False)
		        ulong local11 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
		            ulong local13 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)

		                if (constant11 != 0)
		                else

		                    if (constant13 == 0)
		                    endif
                            

		                    this.Add()
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	System.Void ReadFromDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.Audio.IdleAISoundSystem/IdleAISoundEvent> soundEventQueue = displayClass.soundEventQueue
		this.soundEventQueue = soundEventQueue
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	System.Void WriteToDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.soundEventQueue = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Audio.IdleAISoundBuffer> runtime_idleAISoundBuffer = runtimes.runtime_idleAISoundBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Audio.IdleAISound idleAISound = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AggroConsumer aggroConsumer = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	System.Void ScheduleTimeInitialize(ProjectM.Audio.IdleAISoundSystem componentSystem, ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(IdleAISoundSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro/ProjectM.Audio.RunWithoutJobSystem_000027FE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro <>c__DisplayClass_IdleAISound_OnAggro = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnAggro>()
		return



Type: <>c__DisplayClass_IdleAISound_OnDeath


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Audio.IdleAISoundBuffer>& idleAISoundBuffer, ProjectM.Dead& dead)

		this.Add()

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	System.Void ReadFromDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.Audio.IdleAISoundSystem/IdleAISoundEvent> soundEventQueue = displayClass.soundEventQueue
		this.soundEventQueue = soundEventQueue
		Unity.Collections.NativeList`1<Unity.Entities.Entity> deleteBufferQueue = displayClass.deleteBufferQueue
		this.deleteBufferQueue = deleteBufferQueue
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	System.Void WriteToDisplayClass(ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.soundEventQueue = constant1
		Unity.Collections.NativeList`1<Unity.Entities.Entity> deleteBufferQueue = this.deleteBufferQueue
		displayClass.deleteBufferQueue = deleteBufferQueue
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Dead dead = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	System.Void ScheduleTimeInitialize(ProjectM.Audio.IdleAISoundSystem componentSystem, ProjectM.Audio.IdleAISoundSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(IdleAISoundSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath/ProjectM.Audio.RunWithoutJobSystem_00002807$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath <>c__DisplayClass_IdleAISound_OnDeath = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.IdleAISoundSystem/ProjectM.Audio.<>c__DisplayClass_IdleAISound_OnDeath>()
		return



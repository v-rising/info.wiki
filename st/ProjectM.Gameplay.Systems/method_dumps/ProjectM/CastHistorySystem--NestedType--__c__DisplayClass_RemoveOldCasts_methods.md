Type: <>c__DisplayClass_RemoveOldCasts


	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.CastHistoryBufferElement>& castHistoryBuffer, ProjectM.CastHistoryData& data, ProjectM.Behaviours.BehaviourTreeState& behaviourTreeState)

		System.Int32 length = castHistoryBuffer.Length

		T item = .Item

		castHistoryBuffer.RemoveAt(length) //(Int32 index)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	System.Void ReadFromDisplayClass(ProjectM.CastHistorySystem/<>c__DisplayClass2_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	System.Void WriteToDisplayClass(ProjectM.CastHistorySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.serverTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.CastHistoryData castHistoryData = .For(local6) //(Int32 i)

		    ProjectM.Behaviours.BehaviourTreeState behaviourTreeState = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	System.Void ScheduleTimeInitialize(ProjectM.CastHistorySystem componentSystem, ProjectM.CastHistorySystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CastHistorySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts/ProjectM.RunWithoutJobSystem_000005B9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts <>c__DisplayClass_RemoveOldCasts = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastHistorySystem/ProjectM.<>c__DisplayClass_RemoveOldCasts>()
		return



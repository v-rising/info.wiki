Type: <>c__DisplayClass_RemoveOld


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.AggroDamageHistoryBufferElement>& buffer, ProjectM.AggroDamageHistoryConfig& config)

		System.Int32 length = buffer.Length

		T item = .Item
		  = .

		buffer.RemoveAt(length) //(Int32 index)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	System.Void ReadFromDisplayClass(ProjectM.AggroDamageHistorySystem/<>c__DisplayClass2_0& displayClass)
		this.serverTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	System.Void WriteToDisplayClass(ProjectM.AggroDamageHistorySystem/<>c__DisplayClass2_0& displayClass)
		displayClass.serverTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.AggroDamageHistoryConfig aggroDamageHistoryConfig = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	System.Void ScheduleTimeInitialize(ProjectM.AggroDamageHistorySystem componentSystem, ProjectM.AggroDamageHistorySystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AggroDamageHistorySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld/ProjectM.RunWithoutJobSystem_00000010$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld <>c__DisplayClass_RemoveOld = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AggroDamageHistorySystem/ProjectM.<>c__DisplayClass_RemoveOld>()
		return



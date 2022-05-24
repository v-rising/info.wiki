Type: <>c__DisplayClass_UpdateUserHeartCount


	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.UserHeartCount& heart)

		System.Boolean boolean = this.ContainsKey(entity) //(TKey key)

		if (boolean == False)
		    return
		endif
        

		System.Int32 item = this.Item
		heart.HeartCount = item
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	System.Void ReadFromDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> pylonsMap = displayClass.pylonsMap
		this.pylonsMap = pylonsMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	System.Void WriteToDisplayClass(ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)
		displayClass.pylonsMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.UserHeartCount userHeartCount = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	System.Void ScheduleTimeInitialize(ProjectM.PylonstationSystem componentSystem, ProjectM.PylonstationSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PylonstationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount/ProjectM.RunWithoutJobSystem_00000C78$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount <>c__DisplayClass_UpdateUserHeartCount = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PylonstationSystem/ProjectM.<>c__DisplayClass_UpdateUserHeartCount>()
		return



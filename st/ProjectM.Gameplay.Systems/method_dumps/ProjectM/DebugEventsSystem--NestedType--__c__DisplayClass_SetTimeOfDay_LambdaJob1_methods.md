Type: <>c__DisplayClass_SetTimeOfDay_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.ServerTime& serverTime)

		if ( != 1)
		    local3 = local2
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass23_0& displayClass)
		System.Single time = displayClass.time
		ProjectM.Network.SetTimeOfDayEvent setTimeOfDayEvent = displayClass.evt
		this.time = time
		System.Single gameStartTimeOffset = displayClass.gameStartTimeOffset
		this.gameStartTimeOffset = gameStartTimeOffset
		this.timePerDay = constant1
		System.Double newServerTime = displayClass.newServerTime
		this.evt = setTimeOfDayEvent
		this.newServerTime = newServerTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass23_0& displayClass)
		System.Single time = this.time
		displayClass.time = time
		System.Single gameStartTimeOffset = this.gameStartTimeOffset
		displayClass.gameStartTimeOffset = gameStartTimeOffset
		System.Single timePerDay = this.timePerDay
		displayClass.timePerDay = timePerDay
		System.Double newServerTime = this.newServerTime
		displayClass.evt = constant1
		displayClass.newServerTime = newServerTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.ServerTime serverTime = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(serverTime) //(ServerTime& serverTime)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass23_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DebugEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass23_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1/ProjectM.RunWithoutJobSystem_000006AE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1 <>c__DisplayClass_SetTimeOfDay_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob1>()
		return



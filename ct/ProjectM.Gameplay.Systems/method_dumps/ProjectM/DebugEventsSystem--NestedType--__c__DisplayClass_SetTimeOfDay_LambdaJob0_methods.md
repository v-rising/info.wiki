Type: <>c__DisplayClass_SetTimeOfDay_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.DayNightCycle& cycle)
		System.Single nightTimeDurationInSeconds = cycle.NightTimeDurationInSeconds
		this.timePerDay = nightTimeDurationInSeconds
		ulong local3 = 0
		System.Single local5 =  / 24
		System.Single local6 = local5 / 60
		ulong local7 = 0
		this.time = local3
		ulong local8 = 0
		ulong local9 = 0
		this.time = local7
		this.time = local9
		ulong local11 = 0
		this.time = local8
		ProjectM.Network.SetTimeOfDayEvent setTimeOfDayEvent = this.evt
		System.Single dayNightCycleStartTime = cycle.DayNightCycleStartTime
		this.gameStartTimeOffset = dayNightCycleStartTime
		this.time = local11

		if ( == 0)
		    this.time = local11
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass23_0& displayClass)
		ProjectM.Network.SetTimeOfDayEvent setTimeOfDayEvent = displayClass.evt
		this.timePerDay = constant1
		System.Single time = displayClass.time
		this.time = time
		System.Single gameStartTimeOffset = displayClass.gameStartTimeOffset
		this.evt = setTimeOfDayEvent
		this.gameStartTimeOffset = gameStartTimeOffset
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass23_0& displayClass)
		ProjectM.Network.SetTimeOfDayEvent setTimeOfDayEvent = this.evt
		displayClass.timePerDay = constant1
		System.Single time = this.time
		displayClass.time = time
		System.Single gameStartTimeOffset = this.gameStartTimeOffset
		displayClass.evt = setTimeOfDayEvent
		displayClass.gameStartTimeOffset = gameStartTimeOffset
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.DayNightCycle dayNightCycle = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass23_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DebugEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass23_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0/ProjectM.RunWithoutJobSystem_000006A5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0 <>c__DisplayClass_SetTimeOfDay_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_SetTimeOfDay_LambdaJob0>()
		return



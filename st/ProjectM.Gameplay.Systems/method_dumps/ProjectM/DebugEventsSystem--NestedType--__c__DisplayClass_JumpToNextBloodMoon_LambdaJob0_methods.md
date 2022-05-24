Type: <>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.DayNightCycle& cycle)

		System.Int32 int32 = ProjectM.DayNightCycleExtensions.TotalDays(cycle) //(DayNightCycle& dayNightCycle)
		System.Int32 nextBloodMoonDay = cycle.NextBloodMoonDay
		nextBloodMoonDay -= int32
		ulong local6 = 0

		System.Int32 int322 = UnityEngine.Mathf.Max(local6, nextBloodMoonDay) //(Int32 a, Int32 b)
		System.Single nightTimeDurationInSeconds = cycle.NightTimeDurationInSeconds
		this.addTime = nightTimeDurationInSeconds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass22_0& displayClass)
		this.addTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass22_0& displayClass)
		displayClass.addTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.DayNightCycle dayNightCycle = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass22_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DebugEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass22_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0/ProjectM.RunWithoutJobSystem_0000068A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0 <>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_JumpToNextBloodMoon_LambdaJob0>()
		return



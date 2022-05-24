Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DayNightCycle& cycle)

		System.Single timeSinceDayStart = cycle.TimeSinceDayStart
		System.Single dayTimeDurationInSeconds = cycle.DayTimeDurationInSeconds
		this.time = timeSinceDayStart
		this.dayTimeDuration = dayTimeDurationInSeconds

		System.Int32 int32 = ProjectM.DayNightCycleExtensions.TotalDays(cycle) //(DayNightCycle& dayNightCycle)
		this.totalDays = int32

		System.Boolean isBloodMoonDay = cycle.IsBloodMoonDay()
		this.isBloodMoon = isBloodMoonDay
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass6_1& displayClass)
		this.time = constant1
		System.Single dayTimeDuration = displayClass.dayTimeDuration
		this.dayTimeDuration = dayTimeDuration
		System.Int32 totalDays = displayClass.totalDays
		this.totalDays = totalDays
		System.Boolean isBloodMoon = displayClass.isBloodMoon
		this.isBloodMoon = isBloodMoon
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass6_1& displayClass)
		displayClass.time = constant1
		System.Single dayTimeDuration = this.dayTimeDuration
		displayClass.dayTimeDuration = dayTimeDuration
		System.Int32 totalDays = this.totalDays
		displayClass.totalDays = totalDays
		System.Boolean isBloodMoon = this.isBloodMoon
		displayClass.isBloodMoon = isBloodMoon
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DayNightCycle dayNightCycle = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.AnnouncementHUDSystem componentSystem, ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass6_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnnouncementHUDSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.UI.RunWithoutJobSystem_000002A9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return



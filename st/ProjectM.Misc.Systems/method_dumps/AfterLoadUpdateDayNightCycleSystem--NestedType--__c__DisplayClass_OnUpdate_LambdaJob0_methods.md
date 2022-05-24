Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DayNightCycle& cycle)
		  = this.
		System.Int64 local4 = 0x38000000
		local4 += il2cppMethodInfo
		ulong local5 = 0

		ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		  = this.
		System.Byte endHour = cycle.DayTimeSpan.EndHour
		  = this.
		  = this.
		  = this.
		cycle.DayTimeSpan.EndHour = local5
		  = this.
		  = this.
		System.Single morningMoodTransitionDurationBeforeSunrise = cycle.MorningMoodTransitionDurationBeforeSunrise
		cycle.MorningMoodTransitionDurationBeforeSunrise = morningMoodTransitionDurationBeforeSunrise
		System.Single local9 = il2cppMethodInfo * cycle.MorningShadowTransitionDurationBeforeSunrise
		cycle.MorningShadowTransitionDurationBeforeSunrise = local9
		System.Single local10 = il2cppMethodInfo * cycle.MorningShadowTransitionDurationAfterSunrise
		cycle.MorningShadowTransitionDurationAfterSunrise = local10
		System.Single local11 = il2cppMethodInfo * cycle.EveningShadowTransitionDurationBeforeSunset
		cycle.EveningShadowTransitionDurationBeforeSunset = local11
		System.Single local12 = il2cppMethodInfo * cycle.EveningShadowTransitionDurationAfterSunset
		cycle.EveningShadowTransitionDurationAfterSunset = local12
		cycle.BloodMoonFrequency_Min = local5
		  = this.
		cycle.BloodMoonFrequency_Max = local5
		cycle.DayDurationInSeconds = il2cppMethodInfo
		cycle.DayTimeStartInSeconds = 
		cycle.DayTimeDurationInSeconds = 
		cycle.NightTimeDurationInSeconds = il2cppMethodInfo
		local4 += local5
		cycle.BloodMoonBuffBonus = local5
		return



	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DayNightCycle dayNightCycle = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(AfterLoadUpdateDayNightCycleSystem componentSystem, AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AfterLoadUpdateDayNightCycleSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0/RunWithoutJobSystem_00000020$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<AfterLoadUpdateDayNightCycleSystem/<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



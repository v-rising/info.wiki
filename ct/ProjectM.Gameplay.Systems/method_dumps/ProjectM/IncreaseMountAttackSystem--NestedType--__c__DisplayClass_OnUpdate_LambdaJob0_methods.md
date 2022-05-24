Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.BloodBuffScript_Rogue_MountDamageBonus& mountDamageIncreaseBuff, ProjectM.EntityOwner& entityOwner)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .

		    if (boolean == False)
		    endif
            

		    System.Boolean isBloodMoonDay = .IsBloodMoonDay()

		    if (isBloodMoonDay == False)
                goto INSN_181B38390
            endif

		    ProjectM.TimeOfDay timeOfDay = .TimeOfDay

		    if (timeOfDay != 2)
                goto INSN_181B38390
            endif

		    INSN_181B38390:

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.IncreaseMountAttackSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getBlood = constant1
		ProjectM.DayNightCycle dayNight = displayClass.dayNight
		this. = 
		System.Single dayNightCycleStartTime = displayClass.dayNight.DayNightCycleStartTime
		this.dayNight = dayNight
		System.Single morningMoodTransitionDurationBeforeSunrise = displayClass.dayNight.MorningMoodTransitionDurationBeforeSunrise
		this.dayNight.DayNightCycleStartTime = dayNightCycleStartTime
		System.Single morningShadowTransitionDurationBeforeSunrise = displayClass.dayNight.MorningShadowTransitionDurationBeforeSunrise
		this.dayNight.MorningMoodTransitionDurationBeforeSunrise = morningMoodTransitionDurationBeforeSunrise
		System.Single durationBeforeSunDamageAfterSunrise = displayClass.dayNight.DurationBeforeSunDamageAfterSunrise
		this.dayNight.MorningShadowTransitionDurationBeforeSunrise = morningShadowTransitionDurationBeforeSunrise
		System.Int32 bloodMoonFrequency_Min = displayClass.dayNight.BloodMoonFrequency_Min
		this.dayNight.DurationBeforeSunDamageAfterSunrise = durationBeforeSunDamageAfterSunrise
		ProjectM.DayTimeSpan dayTimeSpan = displayClass.dayNight.DayTimeSpan
		this.dayNight.BloodMoonFrequency_Min = bloodMoonFrequency_Min
		System.Int32 ambientBiome = displayClass.dayNight.AmbientBiome
		this.dayNight.DayTimeSpan = dayTimeSpan
		this.dayNight.AmbientBiome = ambientBiome
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> mountIncreasedDamageOwners = displayClass.mountIncreasedDamageOwners
		this.mountIncreasedDamageOwners = mountIncreasedDamageOwners
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.IncreaseMountAttackSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getBlood = constant1
		ProjectM.DayNightCycle dayNight = this.dayNight
		displayClass. = 
		System.Single dayNightCycleStartTime = this.dayNight.DayNightCycleStartTime
		displayClass.dayNight = dayNight
		System.Single morningMoodTransitionDurationBeforeSunrise = this.dayNight.MorningMoodTransitionDurationBeforeSunrise
		displayClass.dayNight.DayNightCycleStartTime = dayNightCycleStartTime
		System.Single morningShadowTransitionDurationBeforeSunrise = this.dayNight.MorningShadowTransitionDurationBeforeSunrise
		displayClass.dayNight.MorningMoodTransitionDurationBeforeSunrise = morningMoodTransitionDurationBeforeSunrise
		System.Single durationBeforeSunDamageAfterSunrise = this.dayNight.DurationBeforeSunDamageAfterSunrise
		displayClass.dayNight.MorningShadowTransitionDurationBeforeSunrise = morningShadowTransitionDurationBeforeSunrise
		System.Int32 bloodMoonFrequency_Min = this.dayNight.BloodMoonFrequency_Min
		displayClass.dayNight.DurationBeforeSunDamageAfterSunrise = durationBeforeSunDamageAfterSunrise
		ProjectM.DayTimeSpan dayTimeSpan = this.dayNight.DayTimeSpan
		displayClass.dayNight.BloodMoonFrequency_Min = bloodMoonFrequency_Min
		System.Int32 ambientBiome = this.dayNight.AmbientBiome
		displayClass.dayNight.DayTimeSpan = dayTimeSpan
		displayClass.dayNight.AmbientBiome = ambientBiome
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> mountIncreasedDamageOwners = this.mountIncreasedDamageOwners
		displayClass.mountIncreasedDamageOwners = mountIncreasedDamageOwners
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.BloodBuffScript_Rogue_MountDamageBonus bloodBuffScript_Rogue_MountDamageBonus = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.IncreaseMountAttackSystem componentSystem, ProjectM.IncreaseMountAttackSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(IncreaseMountAttackSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000007B6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.IncreaseMountAttackSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



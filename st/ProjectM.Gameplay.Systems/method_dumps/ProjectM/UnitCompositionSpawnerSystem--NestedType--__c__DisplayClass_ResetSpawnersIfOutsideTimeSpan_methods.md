Type: <>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits, ProjectM.UnitCompositionSpawner& compositionSpawner)
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ProjectM.UnitUptimeSetting item = .Item

		        if (constant26 != 1)

		            ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		              =  * .
		        else
		            System.Single local13 =  * 60
		            System.Single local14 = local13 * 60
		        endif
                

		        if ( != 0)
                    goto INSN_180721F7E
                endif
		        ulong local16 = 0

		        System.Int32 length = activeUnits.Length

		        if (length <= 0)
                    goto INSN_180721E4E
                endif

		        T item2 = activeUnits.Item

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_180721E33
                endif
		        EntityCommandBufferSafe commandBuffer = this.commandBuffer

		        T item3 = .Item

		        ProjectM.Shared.DestroyUtility.Destroy()

		        T item4 = .Item

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_180721E33
                endif

		        T item5 = .Item

		        Unity.Entities.DynamicBuffer`1<T> item6 = .Item
		        ulong local28 = 0

		        System.Int32 length2 = .Length

		        if (length2 <= 0)
                    goto INSN_180721E33
                endif
		        EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		        T item7 = .Item
		          = .

		        ProjectM.Shared.DestroyUtility.Destroy()
		        local28 += 1

		        System.Int32 length3 = .Length

		        INSN_180721E33:
		        local16 += 1

		        System.Int32 length4 = activeUnits.Length

		        INSN_180721E4E:

		        activeUnits.Clear()
		        Unity.Mathematics.Random random = this.random
		        System.UInt32 local39 = random.state
		        this.random = local39

		        System.Boolean boolean5 = local39.TryGetNextValidTime()

		        if (boolean5 == False)
                    goto INSN_180721F79
                endif
		        ulong local51 = 0

		        ..ctor(random) //(T value)
		        compositionSpawner.RespawnTime = local51

		        INSN_180721F79:
		        compositionSpawner.ForceDespawn = False
		    endif
            

		    System.Boolean isInTimeSpan = ProjectM.GameDateTimeExtensions.IsInTimeSpan()

		    if (isInTimeSpan == False)
                goto INSN_180721FA0
            endif

		    if (compositionSpawner.ForceDespawn == False)
                goto INSN_180722162
            endif

		    INSN_180721FA0:
		    ulong local54 = 0

		    System.Int32 length5 = activeUnits.Length

		    if (length5 <= 0)
                goto INSN_18072214E
            endif

		    T item8 = activeUnits.Item

		    System.Boolean boolean6 = .HasComponent()

		    if (boolean6 == False)
                goto INSN_180722133
            endif
		    EntityCommandBufferSafe commandBuffer3 = this.commandBuffer

		    T item9 = .Item

		    ProjectM.Shared.DestroyUtility.Destroy()

		    T item10 = .Item

		    System.Boolean boolean7 = .HasComponent()

		    if (boolean7 == False)
                goto INSN_180722133
            endif

		    T item11 = .Item

		    Unity.Entities.DynamicBuffer`1<T> item12 = .Item
		    ulong local66 = 0

		    System.Int32 length6 = .Length

		    if (length6 <= 0)
                goto INSN_180722133
            endif
		    EntityCommandBufferSafe commandBuffer4 = this.commandBuffer

		    T item13 = .Item
		      = .

		    ProjectM.Shared.DestroyUtility.Destroy()
		    local66 += 1

		    System.Int32 length7 = .Length

		    INSN_180722133:
		    local54 += 1

		    System.Int32 length8 = activeUnits.Length

		    INSN_18072214E:

		    activeUnits.Clear()
		    compositionSpawner.ForceDespawn = False

		    INSN_180722162:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	System.Void ReadFromDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Mathematics.Random random = displayClass.random
		System.Single dayNightCycleStartTime = displayClass.dayNightCycle.DayNightCycleStartTime
		this.random = random
		this.prefabLookupMap = constant1
		ProjectM.DayNightCycle dayNightCycle = displayClass.dayNightCycle
		this.dayNightCycle = dayNightCycle
		System.Single morningMoodTransitionDurationBeforeSunrise = displayClass.dayNightCycle.MorningMoodTransitionDurationBeforeSunrise
		this.dayNightCycle.DayNightCycleStartTime = dayNightCycleStartTime
		System.Single morningShadowTransitionDurationBeforeSunrise = displayClass.dayNightCycle.MorningShadowTransitionDurationBeforeSunrise
		this.dayNightCycle.MorningMoodTransitionDurationBeforeSunrise = morningMoodTransitionDurationBeforeSunrise
		System.Single durationBeforeSunDamageAfterSunrise = displayClass.dayNightCycle.DurationBeforeSunDamageAfterSunrise
		this.dayNightCycle.MorningShadowTransitionDurationBeforeSunrise = morningShadowTransitionDurationBeforeSunrise
		System.Int32 bloodMoonFrequency_Min = displayClass.dayNightCycle.BloodMoonFrequency_Min
		this.dayNightCycle.DurationBeforeSunDamageAfterSunrise = durationBeforeSunDamageAfterSunrise
		ProjectM.DayTimeSpan dayTimeSpan = displayClass.dayNightCycle.DayTimeSpan
		this.dayNightCycle.BloodMoonFrequency_Min = bloodMoonFrequency_Min
		System.Int32 ambientBiome = displayClass.dayNightCycle.AmbientBiome
		this.dayNightCycle.DayTimeSpan = dayTimeSpan
		this.dayNightCycle.AmbientBiome = ambientBiome
		  = displayClass.
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = displayClass.getAttachedBuffer
		this.getAttachedBuffer = getAttachedBuffer
		this. = ambientBiome
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	System.Void WriteToDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Mathematics.Random random = this.random
		System.Single dayNightCycleStartTime = this.dayNightCycle.DayNightCycleStartTime
		displayClass.random = random
		displayClass.prefabLookupMap = constant1
		ProjectM.DayNightCycle dayNightCycle = this.dayNightCycle
		displayClass.dayNightCycle = dayNightCycle
		System.Single morningMoodTransitionDurationBeforeSunrise = this.dayNightCycle.MorningMoodTransitionDurationBeforeSunrise
		displayClass.dayNightCycle.DayNightCycleStartTime = dayNightCycleStartTime
		System.Single morningShadowTransitionDurationBeforeSunrise = this.dayNightCycle.MorningShadowTransitionDurationBeforeSunrise
		displayClass.dayNightCycle.MorningMoodTransitionDurationBeforeSunrise = morningMoodTransitionDurationBeforeSunrise
		System.Single durationBeforeSunDamageAfterSunrise = this.dayNightCycle.DurationBeforeSunDamageAfterSunrise
		displayClass.dayNightCycle.MorningShadowTransitionDurationBeforeSunrise = morningShadowTransitionDurationBeforeSunrise
		System.Int32 bloodMoonFrequency_Min = this.dayNightCycle.BloodMoonFrequency_Min
		displayClass.dayNightCycle.DurationBeforeSunDamageAfterSunrise = durationBeforeSunDamageAfterSunrise
		ProjectM.DayTimeSpan dayTimeSpan = this.dayNightCycle.DayTimeSpan
		displayClass.dayNightCycle.BloodMoonFrequency_Min = bloodMoonFrequency_Min
		System.Int32 ambientBiome = this.dayNightCycle.AmbientBiome
		displayClass.dayNightCycle.DayTimeSpan = dayTimeSpan
		displayClass.dayNightCycle.AmbientBiome = ambientBiome
		  = this.
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> getAttachedBuffer = this.getAttachedBuffer
		displayClass.getAttachedBuffer = getAttachedBuffer
		displayClass. = ambientBiome
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.UnitCompositionSpawner unitCompositionSpawner = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	System.Void ScheduleTimeInitialize(ProjectM.UnitCompositionSpawnerSystem componentSystem, ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnitCompositionSpawnerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitUptimeSetting> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UnitUptimeSetting>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UnitUptimeSetting_0 = constant13
		this._ComponentDataFromEntity_UnitUptimeSetting_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Health_1 = constant15
		this._ComponentDataFromEntity_Health_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan/ProjectM.RunWithoutJobSystem_00000AB8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan <>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_ResetSpawnersIfOutsideTimeSpan>()
		return



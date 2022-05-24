Type: <>c__DisplayClass_PrintRespawnTimers_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitCompositionSpawnerDebugName& name, ProjectM.UnitCompositionSpawner& compositionSpawner, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits)
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        ProjectM.UnitUptimeSetting item = .Item

		        System.Int32 length = .Length

		        if ( == local7)

		            System.Boolean isInTimeSpan = ProjectM.GameDateTimeExtensions.IsInTimeSpan()

		            if (isInTimeSpan != False)
		                local15 = CurrentTimeRequirement
		                  = name.
		                  = name.
		                  = name.
		                  = name.
		                  = name.
		                  = name.
		                  = name.

		                System.String string = System.String.Format("{0} - {1} - Waiting for spawn conditions to be met!", local15, local15) //(String format, Object arg0, Object arg1)
		            else
		                local20 = CurrentTimeRequirement
		                  = name.
		                  = name.
		                  = name.
		                  = name.
		                  = name.
		                  = name.
		                  = name.
		            endif
                    
		            System.Object[] local23 = new System.Object[4]
		            local23[0] = local23
		              = name.
		              = name.
		              = name.
		              = name.
		              = name.
		              = name.
		              = name.
		            local23[1] = local23
		            local23[2] = local23

		            if (local23 != 0)
		                ulong local28 = 0

		                ..ctor(local23) //(T value)
		            else
		                ulong local29 = 0
		            endif
                    
		            throw new System.IndexOutOfRangeException()

		            System.String string2 = System.String.Format("{0} - {1} - Respawn Time: {2} Time until respawn: {3} seconds!", local23) //(String format, Object[] args)
		        endif
                

		        Engine.Console.StunConsole.Write(string2) //(String message)

		        ProjectM.DayNightCycleExtensions/TimeScale timeScale = ProjectM.DayNightCycleExtensions.GetTimeScale()
		        System.Single local36 =  * 60
		        System.Single local37 = local36 * 60
		        System.Object[] local38 = new System.Object[4]

		        if (local38 == 0)
                    goto INSN_1825E2100
                endif

		        if (local38 == 0)
                    goto INSN_1825E2417
                endif

		        INSN_1825E2100:
		        local38[0] = local38

		        if (local38 == 0)
                    goto INSN_1825E218D
                endif

		        if (local38 == 0)
                    goto INSN_1825E2437
                endif

		        INSN_1825E218D:
		        local38[1] = local38

		        System.Int32 length2 = .Length

		        if (length2 == 0)
                    goto INSN_1825E21FB
                endif

		        if (length2 == 0)
                    goto INSN_1825E2457
                endif

		        INSN_1825E21FB:
		        local38[2] = length2

		        if (local42 == 0)
                    goto INSN_1825E2261
                endif

		        if (local42 == 0)
                    goto INSN_1825E2477
                endif

		        INSN_1825E2261:
		        local38[3] = local42

		        System.String string3 = System.String.Format("{0} - {1} - Active with {2} spawns! Active for another {3} seconds!", local38) //(String format, Object[] args)

		        Engine.Console.StunConsole.Write(string3) //(String message)

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_1825E23B3
                endif
		        ProjectM.ServerConsoleCommandSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        T item2 = <>4__this.Item

		        System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, local29) //(EntityManager entityManager, Entity entity)

		        System.String string4 = System.String.Format("	- Unit {0}: {1}", length3, debugName) //(String format, Object arg0, Object arg1)

		        Engine.Console.StunConsole.Write(string4) //(String message)
		        local23 += 1

		        System.Int32 length4 = .Length

		        INSN_1825E23B3:
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass17_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		System.Single dayNightCycleStartTime = displayClass.dayNightCycle.DayNightCycleStartTime
		this.serverTime = serverTime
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
		ProjectM.ServerConsoleCommandSystem <>4__this = displayClass.<>4__this
		this.dayNightCycle.AmbientBiome = ambientBiome
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass17_0& displayClass)
		System.Double serverTime = this.serverTime
		System.Single dayNightCycleStartTime = this.dayNightCycle.DayNightCycleStartTime
		displayClass.serverTime = serverTime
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
		ProjectM.ServerConsoleCommandSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.UnitCompositionSpawner> runtime_compositionSpawner = runtimes.runtime_compositionSpawner
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UnitCompositionSpawnerDebugName unitCompositionSpawnerDebugName = .For(local5) //(Int32 i)

		    ProjectM.UnitCompositionSpawner unitCompositionSpawner = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerConsoleCommandSystem componentSystem, ProjectM.ServerConsoleCommandSystem/<>c__DisplayClass17_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServerConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass17_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitUptimeSetting> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UnitUptimeSetting>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UnitUptimeSetting_0 = constant10
		this._ComponentDataFromEntity_UnitUptimeSetting_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0 <>c__DisplayClass_PrintRespawnTimers_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerConsoleCommandSystem/ProjectM.<>c__DisplayClass_PrintRespawnTimers_LambdaJob0>()
		return



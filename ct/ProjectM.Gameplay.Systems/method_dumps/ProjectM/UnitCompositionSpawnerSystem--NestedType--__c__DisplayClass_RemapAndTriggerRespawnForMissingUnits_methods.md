Type: <>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitCompositionSpawner& compositionSpawner, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry>& compositionGroups, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry>& compositionUnits)
		ulong local7 = 0

		System.Int32 length = .Length
		System.Boolean local10 = length > 0
		ulong local11 = 0

		System.Int32 length2 = .Length

		if (length2 > 0)

		    T item = .Item
		    ulong local14 = 0
		      = .
		      = .

		    if (this.s_RunWithoutJobSystemDelegateFieldBurst > local14)
		        ulong local17 = 0
		        ulong local18 = 0

		        [instruction error - managed method being called is null]

		        if (constant28 == 0)
		            local14 += 1
		            local17 += 16
		        else
		            ulong local20 = 0

		            local15.set_Item(local11, local18) //(Int32 index, T value)
		        endif
                
		        ulong local21 = 0
		        ulong local22 = 0

		        if ( <= local22)
                    goto INSN_181C4E63D
                endif
		        Unity.Collections.NativeArray`1<ProjectM.DetachEntityFromSpawnerEvent> detachEvents = this.detachEvents

		        if (local20 == 0)
                    goto INSN_181C4E62E
                endif

		        [instruction error - managed method being called is null]

		        if (local20 != 0)
                    goto INSN_181C4E660
                endif

		        INSN_181C4E62E:
		        local21 += 1
		        local22 += 12

		        INSN_181C4E63D:

		        System.Boolean boolean = .HasComponent()

		        if (boolean == False)
                    goto INSN_181C4E667
                endif

		        INSN_181C4E660:

		        INSN_181C4E667:

		        System.Boolean boolean2 = .HasComponent()
		        System.Boolean local31 = boolean2 == False

		        if (boolean2 != False)
                    goto INSN_181C4E696
                endif

		        INSN_181C4E696:

		        if ( == 0)
                    goto INSN_181C4E80F
                endif

		        System.Boolean boolean3 = .HasComponent()

		        if (boolean3 == False)
                    goto INSN_181C4E906
                endif

		        T item2 = .Item
		          = .
		          = .
		          = .

		        [instruction error - managed method being called is null]

		        if (item2 != 0)
                    goto INSN_181C4E74E
                endif

		        Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		        System.Boolean boolean4 = .RemoveModification()
		        ulong local38 = 0

		        INSN_181C4E74E:

		        [instruction error - managed method being called is null]

		        if (local38 != 0)
                    goto INSN_181C4E79E
                endif

		        Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		        System.Boolean boolean5 = .RemoveModification()
		        ulong local43 = 0

		        INSN_181C4E79E:

		        .set_Item()

		        INSN_181C4E80F:

		        System.Boolean boolean6 = .HasComponent(local7) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_181C4E85C
                endif

		        ProjectM.UnitRespawnTime item5 = .Item

		        INSN_181C4E85C:
		        Unity.Mathematics.Random random = this.random
		        System.UInt32 local49 = random.state
		        this.random = local49
		        ulong local50 = 0
		        System.Single local51 = local16 * compositionSpawner.RespawnTimeModifier

		        ..ctor(random) //(T value)

		        .set_Item()

		        INSN_181C4E906:
		        local11 += 1

		        System.Int32 length3 = .Length
		    endif
            

		    if (local10 == False)
                goto INSN_181C4EB7A
            endif

		    if (compositionSpawner.DestroyWhenAllDead != False)
                goto INSN_181C4EB5D
            endif
		    ProjectM.PrefabGUID uptimeSettings = compositionSpawner.UptimeSettings

		    System.Boolean boolean7 = .TryGetValue(uptimeSettings, local7) //(TKey key, TValue& item)

		    if (boolean7 == False)
                goto INSN_181C4EAC5
            endif

		    System.Boolean boolean8 = .HasComponent(local7) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_181C4EAC5
            endif

		    T item6 = .Item
		    Unity.Mathematics.Random random2 = this.random
		    System.UInt32 local60 = random2.state
		      = .
		    this.random = local60

		    System.Boolean boolean9 = local60.TryGetNextValidTime()

		    if (boolean9 == False)
                goto INSN_181C4EB47
            endif

		    INSN_181C4EAC5:
		    Unity.Mathematics.Random random3 = this.random
		    System.UInt32 local72 = random3.state
		    System.Single maxRespawnTime = compositionSpawner.MaxRespawnTime
		    this.random = local72
		    System.Single local74 = maxRespawnTime * compositionSpawner.RespawnTimeModifier
		    ulong local75 = 0

		    ..ctor(random3) //(T value)
		    compositionSpawner.RespawnTime = local75

		    INSN_181C4EB47:
		    compositionSpawner.ForceDespawn = False

		    .Clear()

		    INSN_181C4EB5D:
		    ulong local78 = 0

		    ProjectM.Shared.DestroyUtility.Destroy(local75, entity, local78) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)

		    INSN_181C4EB7A:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	System.Void ReadFromDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeArray`1<ProjectM.ReplaceAIEvent> replaceEvents = displayClass.replaceEvents
		Unity.Mathematics.Random random = displayClass.random
		System.Single dayNightCycleStartTime = displayClass.dayNightCycle.DayNightCycleStartTime
		this.random = random
		this.replaceEvents = replaceEvents
		Unity.Collections.NativeArray`1<ProjectM.DetachEntityFromSpawnerEvent> detachEvents = displayClass.detachEvents
		this.detachEvents = detachEvents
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
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		this.prefabLookupMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	System.Void WriteToDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Mathematics.Random random = this.random
		System.Single dayNightCycleStartTime = this.dayNightCycle.DayNightCycleStartTime
		displayClass.random = random
		displayClass.replaceEvents = constant1
		Unity.Collections.NativeArray`1<ProjectM.DetachEntityFromSpawnerEvent> detachEvents = this.detachEvents
		displayClass.detachEvents = detachEvents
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
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 112 = 112
		firstEntityIndex = chunkIndex

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.FormationOffsetBuffer> runtime_offsets = runtimes.runtime_offsets
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.UnitCompositionGroupEntry> runtime_compositionGroups = runtimes.runtime_compositionGroups
		  = runtimes.
		  = runtimes.
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.UnitCompositionSpawner unitCompositionSpawner = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer3 = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer4 = .For()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	System.Void ScheduleTimeInitialize(ProjectM.UnitCompositionSpawnerSystem componentSystem, ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnitCompositionSpawnerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant18
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Health_1 = constant22
		this._ComponentDataFromEntity_Health_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitRespawnTime> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.UnitRespawnTime>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_UnitRespawnTime_2 = constant25
		this._ComponentDataFromEntity_UnitRespawnTime_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Follower> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Follower>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Follower_3 = constant28
		this._ComponentDataFromEntity_Follower_3.m_Cache = m_Cache4

		Unity.Entities.BufferFromEntity`1<ProjectM.EntityModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.EntityModificationBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_EntityModificationBuffer_4 = constant31
		this. = m_Cache4

		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.IntModificationBuffer>()
		  = bufferFromEntity2.
		this._BufferFromEntity_IntModificationBuffer_5 = constant35
		this. = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitUptimeSetting> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.UnitUptimeSetting>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_UnitUptimeSetting_6 = constant37
		this._ComponentDataFromEntity_UnitUptimeSetting_6.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits/ProjectM.RunWithoutJobSystem_00000AC1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits <>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_RemapAndTriggerRespawnForMissingUnits>()
		return



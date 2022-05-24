Type: <>c__DisplayClass_SpawnUnits


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitCompositionSpawner& compositionSpawner, Unity.Entities.DynamicBuffer`1<ProjectM.FormationOffsetBuffer>& offsets, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupEntry>& compositionGroups, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionGroupUnitEntry>& compositionUnits)
		ulong local9 = 0

		T item = local9.Item
		  = .

		T item2 = local9.Item

		if (compositionSpawner.Initialized == False)

		    .set_Item()

		    .set_Item()
		    compositionSpawner.Initialized = True
		endif
        

		if (compositionSpawner.CanSpawn == False)
            goto INSN_181C521B5
        endif
		ulong local14 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst <= local14)
            goto INSN_181C5133B
        endif

		Unity.Mathematics.float3 position = local9.Position
		System.Single single = position.z

		if (compositionSpawner.WasDisabled != False)
            goto INSN_181C51308
        endif
		Unity.Mathematics.float2 playerRange = compositionSpawner.PlayerRange

		INSN_181C51308:
		System.Single single2 = compositionSpawner.PlayerRange.y

		if (single2 >= )
            goto INSN_181C5132C
        endif
		local14 += 1
		local14 += 64

		INSN_181C5132C:
		System.Int64 local22 = 1

		INSN_181C5133B:

		System.Int32 length = local9.Length

		if (length != 0)
            goto INSN_181C51DDC
        endif

		if (local14 == 0)
            goto INSN_181C5137D
        endif

		System.Double value = .Value

		INSN_181C5137D:
		ulong local25 = 0

		System.Int32 length2 = offsets.Length

		if (length2 <= 0)
            goto INSN_181C51517
        endif

		T item3 = offsets.Item
		  = .
		  = .

		if (offsets != 0)
            goto INSN_181C514FE
        endif

		[instruction error - managed method being called is null]
		  = .
		ulong local29 = 0

		offsets..ctor()

		offsets..ctor()

		offsets.set_Item()

		INSN_181C514FE:
		local25 += 1

		System.Int32 length3 = offsets.Length

		INSN_181C51517:

		if (local22 == 0)
            goto INSN_181C521A4
        endif

		System.Single randomSpawnDelay = ProjectM.UnitCompositionSpawnerSystem.GetRandomSpawnDelay()
		Unity.Mathematics.Random random = this.random
		ulong local35 = 0
		System.Single spawnProbability = compositionSpawner.SpawnProbability
		System.UInt32 local37 = random.state
		System.Single currentSpawnProbability = compositionSpawner.CurrentSpawnProbability
		this.random = local37

		if (local35 > currentSpawnProbability)
            goto INSN_181C51DCA
        endif

		[instruction error - managed method being called is null]

		if (local37 != 0)
            goto INSN_181C515DA
        endif

		if (spawnProbability <= currentSpawnProbability)
            goto INSN_181C515DD
        endif

		INSN_181C515DA:
		currentSpawnProbability = spawnProbability

		INSN_181C515DD:
		compositionSpawner.CurrentSpawnProbability = currentSpawnProbability

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit> dynamicBuffer = local37.SetBuffer<ProjectM.UnitCompositionActiveUnit>()

		local37..ctor()

		local37.Clear()
		ulong local43 = 0
		System.Int32 2 = 2

		local37..ctor(2) //(Allocator allocator)

		System.Int32 length4 = local37.Length

		if (length4 <= 0)
            goto INSN_181C517A3
        endif

		T item4 = local37.Item
		  = .

		if (constant90 != constant91)
            goto INSN_181C51772
        endif
		  = .

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
            goto INSN_181C51757
        endif

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_181C51757
        endif

		ProjectM.DayTimeSpan item5 = .Item

		System.Boolean isInTimeSpan = ProjectM.GameDateTimeExtensions.IsInTimeSpan()

		if (isInTimeSpan == False)
            goto INSN_181C51772
        endif

		INSN_181C51757:

		.Add(local43) //(T& value)

		INSN_181C51772:
		local43 += 1

		System.Int32 length5 = .Length
		ulong local53 = 0

		INSN_181C517A3:
		Unity.Mathematics.Random random2 = this.random
		System.UInt32 local56 = random2.state
		System.UInt32 local57 = random2.state
		this.random = local56
		System.UInt32 local58 = local57 * local56

		System.Int32 length6 = local56.Length

		if (length6 <= 0)
            goto INSN_181C5187A
        endif

		System.Int32 item6 = local56.Item

		T item7 = local56.Item
		  = .

		if (local58 <= local56)
            goto INSN_181C518E9
        endif
		  = .
		local53 += 1
		local58 -= item7

		System.Int32 length7 = local56.Length

		INSN_181C5187A:

		System.Boolean boolean3 = .TryGetValue()

		if (boolean3 == False)
            goto INSN_181C518FC
        endif

		System.Boolean boolean4 = .HasComponent()

		if (boolean4 == False)
            goto INSN_181C518FC
        endif

		ProjectM.DayTimeSpan item8 = .Item
		System.Byte endHour = item8.EndHour

		INSN_181C518E9:
		  = endHour.

		INSN_181C518FC:
		ulong local67 = 0
		compositionSpawner.CurrentTimeRequirement = local67
		compositionSpawner.CurrentTimeRequirement.EndHour = local67
		ulong local68 = 0

		if (local58 <= 0)
            goto INSN_181C5197E
        endif
		System.Int32 0 = 0

		T item9 = .Item
		  = .

		.Add()
		local68 += 1

		INSN_181C5197E:

		..ctor()

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		.AddRange()
		ulong local73 = 0

		if (compositionSpawner.UseRandomSpawn == local73)
            goto INSN_181C51A17
        endif

		System.Int32 length8 = .Length
		this.random = AddRange

		INSN_181C51A17:

		if ( == 0)
            goto INSN_181C51A37
        endif

		System.Double value2 = .Value

		INSN_181C51A37:
		ulong local76 = 0
		ulong local77 = 0
		compositionSpawner.RespawnTime = local76
		compositionSpawner.RespawnTime.has_value = local76

		System.Int32 length9 = .Length

		if (length9 <= 0)
            goto INSN_181C521A4
        endif

		System.Int32 length10 = .Length

		if (length8 >= length10)
            goto INSN_181C521A4
        endif

		ProjectM.PrefabGUID item10 = .Item
		System.Int32 local81 = item10.GuidHash

		T item11 = .Item
		  = .
		  = .

		if (compositionSpawner.UseRandomSpawn != False)
            goto INSN_181C51AFA
        endif
		length8 += 1

		INSN_181C51AFA:

		.RemoveAt(length8) //(Int32 index)

		System.Int32 length11 = .Length

		if (length11 <= 0)
            goto INSN_181C51B58
        endif

		System.Int32 length12 = .Length
		length8 = length12
		this.random = RemoveAt

		INSN_181C51B58:

		System.Boolean boolean5 = .TryGetValue()

		if (boolean5 == False)
            goto INSN_181C51D98
        endif

		T value3 = .Value
		  = .
		Unity.Entities.LookupCache m_Cache = this.getAiGameplayData.m_Cache
		ulong local91 = 0
		  = .
		this.prefabLookupMap = constant154
		  = .
		this.prefabLookupMap = m_Cache
		  = .
		this.prefabLookupMap = constant154
		  = .
		this.prefabLookupMap = m_Cache
		  = .
		this.prefabLookupMap = constant154
		  = .
		this.prefabLookupMap = m_Cache
		  = .
		this.prefabLookupMap = constant154
		this.prefabLookupMap = m_Cache
		  = .
		this.prefabLookupMap = constant155
		  = .
		this.prefabLookupMap = m_Cache
		  = .
		this.prefabLookupMap = constant155
		  = .
		this.prefabLookupMap = m_Cache
		  = .
		this.prefabLookupMap = constant155
		this.prefabLookupMap = m_Cache

		System.Boolean boolean6 = ProjectM.UnitCompositionSpawnerSystem.TrySpawnUnit()

		if (boolean6 != False)
            goto INSN_181C51D3F
        endif

		local81..ctor()

		INSN_181C51D3F:
		ulong local100 = 0

		System.Int32 int32 = local81.Add()

		INSN_181C51D98:
		local81 += 1

		System.Int32 length13 = local81.Length

		INSN_181C51DCA:
		compositionSpawner.CurrentSpawnProbability = spawnProbability

		INSN_181C51DDC:

		System.Int32 length14 = local81.Length
		ulong local104 = 0

		System.Int32 length15 = local81.Length

		if (length15 <= 0)
            goto INSN_181C521A4
        endif

		T item12 = local81.Item
		  = .
		  = .

		if (local81 == 0)
            goto INSN_181C52180
        endif
		System.Int64 local107 = 0

		if (local107 == 0)
            goto INSN_181C52180
        endif

		T item13 = local107.Item
		  = .
		  = .

		T value4 = local107.Value
		  = .

		Unity.Mathematics.float3 item14 = local107.Item
		  = item14.

		Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit> dynamicBuffer2 = local107.SetBuffer<ProjectM.UnitCompositionActiveUnit>()
		 += 3760
		  = dynamicBuffer2.
		local107. = constant179
		  = dynamicBuffer2.
		local107. = local100
		  = dynamicBuffer2.
		local107. = constant179
		  = dynamicBuffer2.
		local107. = local100
		  = dynamicBuffer2.
		local107. = constant179
		  = dynamicBuffer2.
		local107. = local100
		  = dynamicBuffer2.
		local107. = constant179
		local107. = local100
		  = dynamicBuffer2.
		local107.m_value = constant180
		  = dynamicBuffer2.
		local107. = local100
		  = dynamicBuffer2.
		local107. = constant180
		  = dynamicBuffer2.
		local107. = local100
		  = dynamicBuffer2.
		local107. = constant180
		local107. = local100
		ulong local113 = 0

		System.Boolean boolean7 = ProjectM.UnitCompositionSpawnerSystem.TrySpawnUnit()

		if (boolean7 == False)
            goto INSN_181C520B1
        endif

		INSN_181C520B1:

		System.Int32 length16 = local104.Length

		if (length16 <= 0)
            goto INSN_181C52160
        endif

		if (local113 != null)

		    T item15 = local104.Item
		      = .
		      = .
		else
		endif
        

		System.Int32 int322 = local104.Add()
		local113 += 1

		System.Int32 length17 = local104.Length
		endwhile
    
		goto INSN_181C52116
    

		INSN_181C52180:
		local113 += 1

		System.Int32 length18 = local104.Length

		INSN_181C521A4:

		INSN_181C521B5:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	System.Void ReadFromDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Collections.NativeArray`1<Unity.Transforms.LocalToWorld> playerTranslations = displayClass.playerTranslations
		Unity.Mathematics.Random random = displayClass.random
		System.Single dayNightCycleStartTime = displayClass.dayNightCycle.DayNightCycleStartTime
		this.random = random
		this.playerTranslations = playerTranslations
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
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		this.prefabLookupMap = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscAiGameplayData> getAiGameplayData = displayClass.getAiGameplayData
		Unity.Entities.LookupCache m_Cache = displayClass.getAiGameplayData.m_Cache
		this.getAiGameplayData = getAiGameplayData
		this.getAiGameplayData.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	System.Void WriteToDisplayClass(ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)
		Unity.Mathematics.Random random = this.random
		System.Single dayNightCycleStartTime = this.dayNightCycle.DayNightCycleStartTime
		displayClass.random = random
		displayClass.playerTranslations = constant1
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
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscAiGameplayData> getAiGameplayData = this.getAiGameplayData
		Unity.Entities.LookupCache m_Cache = this.getAiGameplayData.m_Cache
		displayClass.getAiGameplayData = getAiGameplayData
		displayClass.getAiGameplayData.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 112 = 112
		firstEntityIndex = chunkIndex

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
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

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits/LambdaParameterValueProviders/Runtimes& runtimes)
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

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	System.Void ScheduleTimeInitialize(ProjectM.UnitCompositionSpawnerSystem componentSystem, ProjectM.UnitCompositionSpawnerSystem/<>c__DisplayClass8_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnitCompositionSpawnerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant13
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant17
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DayTimeSpan> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.DayTimeSpan>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_DayTimeSpan_2 = constant21
		this._ComponentDataFromEntity_DayTimeSpan_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_EntityInput_3 = constant23
		this._ComponentDataFromEntity_EntityInput_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits/ProjectM.RunWithoutJobSystem_00000ACA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits <>c__DisplayClass_SpawnUnits = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnitCompositionSpawnerSystem/ProjectM.<>c__DisplayClass_SpawnUnits>()
		return



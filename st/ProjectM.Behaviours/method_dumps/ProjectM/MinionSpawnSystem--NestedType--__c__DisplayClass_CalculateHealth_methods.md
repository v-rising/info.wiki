Type: <>c__DisplayClass_CalculateHealth


	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Health& health, ProjectM.MinionSpawnData& minionSpawnData, ProjectM.Minion& minion, ProjectM.UnitLevel& unitLevel, ProjectM.EntityOwner& entityOwner)
		ulong local7 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		    System.Single overrideMaxHealth = minionSpawnData.OverrideMaxHealth
		    ulong local10 = 0

		    if (boolean == False)
		        ProjectM.PrefabGUID healthSettingsPrefabGuid = minionSpawnData.HealthSettingsPrefabGuid

		        Unity.Entities.Entity item = this.Item

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        ulong local14 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item3 = .Item
		              = .
		              = .

		            if (item3 != constant26)
		                local14 += 1

		                System.Int32 length2 = .Length
		            else
		                ProjectM.CurveCollection curveCollection = this.curveCollection
		                System.Single local23 =  / 100

		                System.Single single = .Evaluate(local23, curveCollection) //(Single t, CurveCollection curveCollection)

		                System.Single single2 = Unity.Mathematics.math.clamp(single, local10, 1) //(Single x, Single a, Single b)
		            endif
                    
		        endif
                
		        System.Single maxHealthFactor = minionSpawnData.MaxHealthFactor

		        if (maxHealthFactor <= local10)
                    goto INSN_180606364
                endif

		        INSN_180606364:

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_18060643E
                endif
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.

		        if (boolean2 != False)
                    goto INSN_1806063B0
                endif
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.
		          = boolean2.

		        INSN_18060643E:
		          = local10 * boolean2.

		        ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.ForceSet()
		        System.UInt16 _Identifier = modifiableFloat._Identifier
		        health.Value = overrideMaxHealth
		        health.MaxHealth._Identifier = _Identifier
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	System.Void ReadFromDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		ProjectM.CurveCollection curveCollection = displayClass.curveCollection
		this.curveCollection = curveCollection
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	System.Void WriteToDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.CurveCollection curveCollection = this.curveCollection
		displayClass.curveCollection = curveCollection
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MinionSpawnData> runtime_minionSpawnData = runtimes.runtime_minionSpawnData
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.UnitLevel> runtime_unitLevel = runtimes.runtime_unitLevel
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Health health = .For(local5) //(Int32 i)

		    ProjectM.MinionSpawnData minionSpawnData = .For(local5) //(Int32 i)

		    ProjectM.Minion minion = .For(local5) //(Int32 i)

		    ProjectM.UnitLevel unitLevel = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	System.Void ScheduleTimeInitialize(ProjectM.MinionSpawnSystem componentSystem, ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MinionSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UnitStats_0 = constant12
		this._ComponentDataFromEntity_UnitStats_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.UnitStatsSettingsElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.UnitStatsSettingsElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_UnitStatsSettingsElement_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth/ProjectM.RunWithoutJobSystem_00000195$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth <>c__DisplayClass_CalculateHealth = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateHealth>()
		return



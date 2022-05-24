Type: <>c__DisplayClass_CalculateUnitStats


	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitLevel& unitLevel, ProjectM.MinionSpawnData& minionSpawnData, ProjectM.Minion& minion, ProjectM.EntityOwner& entityOwner)

		System.Boolean boolean = .HasComponent()
		ulong local8 = 0

		if (boolean != False)
		      = boolean.
		    this._ComponentDataFromEntity_UnitStats_0 = constant15
		      = boolean.
		    this._ComponentDataFromEntity_UnitStats_0 = 
		      = boolean.
		    this._ComponentDataFromEntity_UnitStats_0 = constant15
		      = boolean.
		    this._ComponentDataFromEntity_UnitStats_0 = 
		      = boolean.
		    this._ComponentDataFromEntity_UnitStats_0 = constant15
		      = boolean.
		    this._ComponentDataFromEntity_UnitStats_0 = 
		      = boolean.
		    this._ComponentDataFromEntity_UnitStats_0 = constant15
		    this._ComponentDataFromEntity_UnitStats_0 = 

		    if (boolean == False)
		          = boolean.
		        this._ComponentDataFromEntity_UnitStats_0 = constant16
		          = boolean.
		        this._ComponentDataFromEntity_UnitStats_0 = 
		          = boolean.
		        this._ComponentDataFromEntity_UnitStats_0 = constant16
		          = boolean.
		        this._ComponentDataFromEntity_UnitStats_0 = 
		          = boolean.
		          = boolean.
		        this._ComponentDataFromEntity_UnitStats_0 = constant16
		        this._ComponentDataFromEntity_UnitStats_0 = 
		        this._ComponentDataFromEntity_UnitStats_0 = boolean
		    else
		    endif
            
		    ProjectM.PrefabGUID physicalPowerSettingsPrefabGuid = minionSpawnData.PhysicalPowerSettingsPrefabGuid

		    Unity.Entities.Entity item = this.Item

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ProjectM.PrefabGUID spellPowerSettingsPrefabGuid = minionSpawnData.SpellPowerSettingsPrefabGuid

		    Unity.Entities.Entity item3 = this.Item

		    Unity.Entities.DynamicBuffer`1<T> item4 = .Item

		    if ( <= local8)
                goto INSN_181AD6A1A
            endif

		    INSN_181AD6A1A:
		    ProjectM.UnitBaseStatsType unitStatsUnitBaseStatsType = minionSpawnData.UnitStatsUnitBaseStatsType
		    ProjectM.CurveCollection curveCollection = this.curveCollection

		    ProjectM.ModifiableFloat modifiableFloat = ProjectM.MinionSpawnSystem.CalculateStat()
		    local16 = local17
		    ProjectM.UnitBaseStatsType unitStatsUnitBaseStatsType2 = minionSpawnData.UnitStatsUnitBaseStatsType
		    ProjectM.CurveCollection curveCollection2 = this.curveCollection

		    ProjectM.ModifiableFloat modifiableFloat2 = ProjectM.MinionSpawnSystem.CalculateStat()
		    System.UInt16 _Identifier = modifiableFloat2._Identifier
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.

		    if ( != local8)
                goto INSN_181AD6AF0
            endif
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		      = _Identifier.
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	System.Void ReadFromDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		ProjectM.CurveCollection curveCollection = displayClass.curveCollection
		this.curveCollection = curveCollection
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	System.Void WriteToDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.prefabLookupMap = constant1
		ProjectM.CurveCollection curveCollection = this.curveCollection
		displayClass.curveCollection = curveCollection
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MinionSpawnData> runtime_minionSpawnData = runtimes.runtime_minionSpawnData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UnitLevel unitLevel = .For(local5) //(Int32 i)

		    ProjectM.MinionSpawnData minionSpawnData = .For(local5) //(Int32 i)

		    ProjectM.Minion minion = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	System.Void ScheduleTimeInitialize(ProjectM.MinionSpawnSystem componentSystem, ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MinionSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UnitStats_0 = constant11
		this._ComponentDataFromEntity_UnitStats_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.UnitStatsSettingsElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.UnitStatsSettingsElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_UnitStatsSettingsElement_1 = constant13
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats/ProjectM.RunWithoutJobSystem_0000019E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats <>c__DisplayClass_CalculateUnitStats = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_CalculateUnitStats>()
		return



Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.TakeDamageInSun& takeDamage, ProjectM.TakeDamageInSunDebuffState& debuffState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local6 = 0
		ulong local7 = 0

		if (constant10 != local6)
		      = local6.

		    ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		    System.Boolean isCoreChunkLoaded = .IsCoreChunkLoaded(terrainChunk) //(TerrainChunk coordinate)

		    if (isCoreChunkLoaded == False)
                goto INSN_180AB39A2
            endif
		endif
        
		ProjectM.ModifiableBool immuneToSun = takeDamage.ImmuneToSun

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit(immuneToSun) //(ModifiableBool e)

		if (constant15 != local7)
            goto INSN_180AB35A9
        endif

		if (takeDamage.SunDamageDisabled == local7)
            goto INSN_180AB35B7
        endif

		INSN_180AB35A9:
		System.Boolean local18 = takeDamage.SunDamageDisabled != local7
		takeDamage.SunDamageDisabled = local18

		INSN_180AB35B7:

		if (boolean == False)
            goto INSN_180AB35C2
        endif
		takeDamage.ChargeValue = local7

		INSN_180AB35C2:

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = constant22
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = 
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = constant22
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = 
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = constant22
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = 
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = constant22
		this._ComponentDataFromEntity_Dead_0 = 

		if (boolean2 != False)
            goto INSN_180AB3630
        endif
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = constant23
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = 
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = constant23
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = 
		  = boolean2.
		  = boolean2.
		this._ComponentDataFromEntity_Dead_0 = constant23
		this._ComponentDataFromEntity_Dead_0 = 
		this._ComponentDataFromEntity_Dead_0 = boolean2

		T item = .Item
		  = .

		if (local7 != 0)
            goto INSN_180AB371E
        endif
		System.Single chargeValue = takeDamage.ChargeValue
		takeDamage.ChargeValue = chargeValue

		INSN_180AB371E:
		System.UInt16 _Identifier = takeDamage.SunChargeUpTime._Identifier

		[instruction error - managed method being called is null]
		System.UInt16 _Identifier2 = takeDamage.SunChargeUpTime._Identifier

		[instruction error - managed method being called is null]

		System.Single sunExposeTimeReductionFactor = ProjectM.ResistanceHelper.GetSunExposeTimeReductionFactor()
		System.Single deltaTime = this.deltaTime
		takeDamage.ChargeValue = deltaTime
		takeDamage.CooldownValue = 1
		System.Single chargeValue2 = takeDamage.ChargeValue
		sunExposeTimeReductionFactor = chargeValue2

		[instruction error - managed method being called is null]

		if (_Identifier2 != constant35)
            goto INSN_180AB37F4
        endif

		if (chargeValue2 <= 1)
            goto INSN_180AB37F8
        endif

		INSN_180AB37F4:

		INSN_180AB37F8:

		[instruction error - managed method being called is null]
		ulong local36 = 0

		if (_Identifier2 != constant36)
            goto INSN_180AB380E
        endif

		if (local36 <= 1)
            goto INSN_180AB3811
        endif

		INSN_180AB380E:
		ulong local37 = 0

		INSN_180AB3811:
		takeDamage.ChargeValue = local37
		System.Single cooldownValue = takeDamage.CooldownValue

		[instruction error - managed method being called is null]

		if (_Identifier2 != constant37)
            goto INSN_180AB3831
        endif

		if (cooldownValue <= 1)
            goto INSN_180AB3835
        endif

		INSN_180AB3831:

		INSN_180AB3835:

		[instruction error - managed method being called is null]

		if (_Identifier2 != constant38)
            goto INSN_180AB3848
        endif

		if (local36 <= 1)
            goto INSN_180AB384B
        endif

		INSN_180AB3848:
		ulong local41 = 0

		INSN_180AB384B:
		takeDamage.CooldownValue = local41

		if (constant41 == local7)
            goto INSN_180AB3991
        endif

		if (local7 == 0)
            goto INSN_180AB391A
        endif
		System.Single chargeValue3 = takeDamage.ChargeValue

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 != False)
            goto INSN_180AB391A
        endif

		System.Boolean boolean4 = .TryGetValue()

		if (boolean4 == False)
            goto INSN_180AB3991
        endif
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		ulong local46 = 0
		System.Int32 2 = 2

		System.Boolean boolean5 = ProjectM.BuffUtility.TrySpawnBuff()

		if (boolean5 == False)
            goto INSN_180AB3991
        endif

		INSN_180AB391A:

		if (1 <= takeDamage.ChargeValue)
            goto INSN_180AB3991
        endif

		System.Boolean boolean6 = .HasComponent()

		if (boolean6 == False)
            goto INSN_180AB395B
        endif
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_180AB395B:
		ulong local53 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean6 == False)
            goto INSN_180AB3991
        endif
		ulong local55 = 0

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local55, boolean6) //(Int32 culture, Boolean bUseUserOverride)

		.SetComponent<ProjectM.TakeDamageInSunDebuffState>()

		INSN_180AB3991:

		INSN_180AB39A2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = displayClass.terrainChunks
		this.isServer = constant1
		System.Boolean sunDamageDisabled = displayClass.sunDamageDisabled
		this.terrainChunks = terrainChunks
		this.sunDamageDisabled = sunDamageDisabled
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		this.prefabLookup = prefabLookup
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = 
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = 
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = 
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = 
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = 
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = 
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = 
		this.buffComponentsFuncs = spawnCommandBuffer
		this.buffComponentsFuncs = constant2
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = this.terrainChunks
		displayClass.isServer = constant1
		System.Boolean sunDamageDisabled = this.sunDamageDisabled
		displayClass.terrainChunks = terrainChunks
		displayClass.sunDamageDisabled = sunDamageDisabled
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = this.prefabLookup
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		displayClass.prefabLookup = prefabLookup
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = 
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = 
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = 
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = 
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = 
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = 
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = 
		displayClass.buffComponentsFuncs = spawnCommandBuffer
		displayClass.buffComponentsFuncs = constant2
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.TakeDamageInSunDebuffState> runtime_debuffState = runtimes.runtime_debuffState
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.TakeDamageInSun takeDamageInSun = .For(local5) //(Int32 i)

		    ProjectM.TakeDamageInSunDebuffState takeDamageInSunDebuffState = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.TakeDamageInSunSystem componentSystem, ProjectM.TakeDamageInSunSystem/<>c__DisplayClass8_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem) //(TakeDamageInSunSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass8_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant15
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UnitStats> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.UnitStats>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_UnitStats_1 = constant19
		this._ComponentDataFromEntity_UnitStats_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ResistanceData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ResistanceData>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_ResistanceData_2 = constant23
		this._ComponentDataFromEntity_ResistanceData_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Buff_3 = constant25
		this._ComponentDataFromEntity_Buff_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000013A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TakeDamageInSunSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



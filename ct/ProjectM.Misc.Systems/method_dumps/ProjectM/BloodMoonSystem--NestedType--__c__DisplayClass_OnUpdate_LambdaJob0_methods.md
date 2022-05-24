Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.BloodMoonBuff& bloodMoonBuff, ProjectM.BloodMoonBuffState& buffState)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
		else
		endif
        

		if (constant12 != 0)
            goto INSN_182A7FFE6
        endif

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_182A7FFBD
        endif

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_182A7FFBD:
		ulong local11 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_182A8006F
        endif
		ulong local13 = 0

		System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local13, boolean2) //(Int32 culture, Boolean bUseUserOverride)

		INSN_182A7FFE6:

		System.Boolean boolean3 = local13.HasComponent()

		if (boolean3 != False)
            goto INSN_182A8006F
        endif

		System.Boolean boolean4 = .TryGetValue()

		if (boolean4 == False)
            goto INSN_182A8006F
        endif
		ulong local18 = 0
		System.Int32 2 = 2

		System.Boolean boolean5 = ProjectM.BuffUtility.TrySpawnBuff()

		if (boolean5 == False)
            goto INSN_182A8006F
        endif

		.SetComponent<ProjectM.BloodMoonBuffState>()

		INSN_182A8006F:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BloodMoonSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = displayClass.prefabLookup
		System.Boolean applyBloodMoonBuff = displayClass.applyBloodMoonBuff
		this.applyBloodMoonBuff = applyBloodMoonBuff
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
		this.buffComponentsFuncs = this
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BloodMoonSystem/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookup = this.prefabLookup
		displayClass.applyBloodMoonBuff = constant1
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
		displayClass.buffComponentsFuncs = this
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.BloodMoonBuff bloodMoonBuff = .For(local5) //(Int32 i)

		    ProjectM.BloodMoonBuffState bloodMoonBuffState = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BloodMoonSystem componentSystem, ProjectM.BloodMoonSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BloodMoonSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant13
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Buff_1 = constant15
		this._ComponentDataFromEntity_Buff_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000031$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BloodMoonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



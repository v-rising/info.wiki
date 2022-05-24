Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability

		System.Boolean boolean = .HasComponent(ability) //(Entity entity)

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity ability2 = castStartedEvent.Ability

		if (constant7 == 0)
		    ulong local8 = 0
		      = this.
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		    EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		    EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer

		    ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server.TrySpawnPrefabOnCast()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    if (constant13 != 0)
                goto INSN_1806A7400
            endif
		      = this.
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap2 = this.prefabLookupMap
		    EntityCommandBufferSafe destroyCommandBuffer2 = this.destroyCommandBuffer
		    EntityCommandBufferSafe spawnCommandBuffer2 = this.spawnCommandBuffer

		    ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server.TrySpawnPrefabOnCast()

		    Unity.Entities.EntityManager entityManager3 = .EntityManager
		    Unity.Entities.Entity abilityGroup = castStartedEvent.AbilityGroup

		    if (constant19 != 0)
                goto INSN_1806A7530
            endif
		      = this.
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap3 = this.prefabLookupMap
		    EntityCommandBufferSafe destroyCommandBuffer3 = this.destroyCommandBuffer
		    EntityCommandBufferSafe spawnCommandBuffer3 = this.spawnCommandBuffer

		    ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server.TrySpawnPrefabOnCast()
		    EntityCommandBufferSafe destroyCommandBuffer4 = this.destroyCommandBuffer

		    .TryRemoveBuff()
		    EntityCommandBufferSafe destroyCommandBuffer5 = this.destroyCommandBuffer

		    .TryRemoveBuff()
		    EntityCommandBufferSafe destroyCommandBuffer6 = this.destroyCommandBuffer

		    .TryRemoveBuff()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/<>c__DisplayClass5_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		System.Int64 local3 = 2
		  = displayClass.
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnStartCast> getSpawnPrefabOnCast = displayClass.getSpawnPrefabOnCast
		this.getSpawnPrefabOnCast = getSpawnPrefabOnCast
		this. = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = getSpawnPrefabOnCast
		this.getBuffComponentFuncs = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/<>c__DisplayClass5_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		System.Int64 local3 = 2
		  = this.
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnStartCast> getSpawnPrefabOnCast = this.getSpawnPrefabOnCast
		displayClass.getSpawnPrefabOnCast = getSpawnPrefabOnCast
		displayClass. = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = getSpawnPrefabOnCast
		displayClass.getBuffComponentFuncs = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityCastStartedEvent) //(AbilityCastStartedEvent& castStartedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server componentSystem, ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCastStarted_SpawnPrefabSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IgnoreInCombatBuff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.IgnoreInCombatBuff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_IgnoreInCombatBuff_0 = constant10
		this._ComponentDataFromEntity_IgnoreInCombatBuff_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCastStarted_SpawnPrefabSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



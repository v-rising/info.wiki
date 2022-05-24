Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DebugEventsSystem/Debug_ApplyBuffDelayed& applyBuffDelayed)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 2 = 2
		ulong local7 = 0

		System.Boolean boolean = ProjectM.BuffUtility.TrySpawnBuff()
		Unity.Entities.Entity prefab = applyBuffDelayed.Prefab

		ProjectM.PrefabGUID item = .Item

		if (item == 0x4DACCB4C)

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    System.Int32 length = .Length

		    if (length > 0)

		        T item3 = .Item

		        System.Int32 int32 = .Add()
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Debug_SpawnBuffs/<>c__DisplayClass1_0& displayClass)
		this.spawnCommandBuffer = constant1
		EntityCommandBufferSafe destroyCommandBuffer = displayClass.destroyCommandBuffer
		this.destroyCommandBuffer = destroyCommandBuffer
		System.Int64 local3 = 2
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = destroyCommandBuffer
		this.getBuffComponentFuncs = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Debug_SpawnBuffs/<>c__DisplayClass1_0& displayClass)
		displayClass.spawnCommandBuffer = constant1
		EntityCommandBufferSafe destroyCommandBuffer = this.destroyCommandBuffer
		System.Int64 local3 = 2
		displayClass.destroyCommandBuffer = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = destroyCommandBuffer
		displayClass.getBuffComponentFuncs = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DebugEventsSystem/Debug_ApplyBuffDelayed debug_ApplyBuffDelayed = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Debug_SpawnBuffs componentSystem, ProjectM.Debug_SpawnBuffs/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(Debug_SpawnBuffs componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant12
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.ReplaceAbilityOnSlotBuff> bufferFromEntity = .GetBufferFromEntity<ProjectM.ReplaceAbilityOnSlotBuff>()
		  = bufferFromEntity.
		this._BufferFromEntity_ReplaceAbilityOnSlotBuff_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000744$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Debug_SpawnBuffs/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



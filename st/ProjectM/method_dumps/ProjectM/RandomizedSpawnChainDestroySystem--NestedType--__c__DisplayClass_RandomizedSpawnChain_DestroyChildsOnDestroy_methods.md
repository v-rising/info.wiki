Type: <>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	System.Void OriginalLambdaBody(ProjectM.RandomizedSpawnChain& activeElement)
		Unity.Entities.Entity spawnChainInstance = activeElement.SpawnChainInstance

		System.Boolean boolean = .HasComponent(spawnChainInstance) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.Entity spawnChainInstance2 = activeElement.SpawnChainInstance

		    System.Boolean boolean2 = .HasComponent(spawnChainInstance2) //(Entity entity)

		    if (boolean2 == False)

		        ProjectM.Shared.DestroyUtility.Destroy()
		    endif
            
		    ulong local10 = 0

		    [instruction error - managed method being called is null]
		    activeElement.SpawnChainInstance = boolean
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	System.Void ReadFromDisplayClass(ProjectM.RandomizedSpawnChainDestroySystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	System.Void WriteToDisplayClass(ProjectM.RandomizedSpawnChainDestroySystem/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RandomizedSpawnChain randomizedSpawnChain = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	System.Void ScheduleTimeInitialize(ProjectM.RandomizedSpawnChainDestroySystem componentSystem, ProjectM.RandomizedSpawnChainDestroySystem/<>c__DisplayClass0_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem) //(RandomizedSpawnChainDestroySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant13
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_DestroyTag_1 = constant15
		this._ComponentDataFromEntity_DestroyTag_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy/ProjectM.RunWithoutJobSystem_00001853$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy <>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RandomizedSpawnChainDestroySystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChain_DestroyChildsOnDestroy>()
		return



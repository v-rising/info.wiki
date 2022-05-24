Type: <>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild


	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RandomizedSpawnChainChild& child)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)

		        T item = .Item
		          = .

		        this.SetComponent<ProjectM.RandomizedSpawnChain>()
		        return
		    endif
            

		    ProjectM.Shared.DestroyUtility.Destroy()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	System.Void ReadFromDisplayClass(ProjectM.RandomizedSpawnChainSpawnSystem/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	System.Void WriteToDisplayClass(ProjectM.RandomizedSpawnChainSpawnSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RandomizedSpawnChainChild randomizedSpawnChainChild = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	System.Void ScheduleTimeInitialize(ProjectM.RandomizedSpawnChainSpawnSystem componentSystem, ProjectM.RandomizedSpawnChainSpawnSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RandomizedSpawnChainSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant14
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_DestroyTag_1 = constant18
		this._ComponentDataFromEntity_DestroyTag_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RandomizedSpawnChain> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.RandomizedSpawnChain>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_RandomizedSpawnChain_2 = constant20
		this._ComponentDataFromEntity_RandomizedSpawnChain_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild/ProjectM.RunWithoutJobSystem_00001835$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild <>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RandomizedSpawnChainSpawnSystem/ProjectM.<>c__DisplayClass_RandomizedSpawnChains_HandleSpawnedChild>()
		return



Type: <>c__DisplayClass_DestroySpawnRegionChildren


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.SpawnRegion_ActiveEntities> activeEntities)
		ulong local3 = 0

		System.Int32 length = activeEntities.Length

		if (length > 0)

		    T item = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 == False)

		            ProjectM.Shared.DestroyUtility.Destroy()
		        endif
                
		        local3 += 1

		        System.Int32 length2 = activeEntities.Length
		    endif
            

		    activeEntities.Clear()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	System.Void ReadFromDisplayClass(ProjectM.SpawnRegionOnDestroySystem/<>c__DisplayClass0_0& displayClass)
		Unity.Entities.EntityCommandBuffer tagDestroyECB = displayClass.tagDestroyECB
		this.tagDestroyECB = tagDestroyECB
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	System.Void WriteToDisplayClass(ProjectM.SpawnRegionOnDestroySystem/<>c__DisplayClass0_0& displayClass)
		displayClass.tagDestroyECB = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	System.Void ScheduleTimeInitialize(ProjectM.SpawnRegionOnDestroySystem componentSystem, ProjectM.SpawnRegionOnDestroySystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnRegionOnDestroySystem componentSystem)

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

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren/ProjectM.RunWithoutJobSystem_000018BF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren <>c__DisplayClass_DestroySpawnRegionChildren = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnRegionOnDestroySystem/ProjectM.<>c__DisplayClass_DestroySpawnRegionChildren>()
		return



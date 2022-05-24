Type: <>c__DisplayClass_FindClosestModelToSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation)
		  = this.
		  = translation.

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Hideable item = .Item

		    if (item != 0)
		    endif
            
		    System.Single closestDistanceSq = this.closestDistanceSq

		    if (closestDistanceSq <= )
                goto INSN_1819670CC
            endif
		    this.closestDistanceSq = 
		    this.hybridModelToInstantiate = entity

		    INSN_1819670CC:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass20_0& displayClass)
		  = displayClass.
		this. = 
		System.Single closestDistanceSq = displayClass.closestDistanceSq
		this.closestDistanceSq = closestDistanceSq
		Unity.Entities.Entity hybridModelToInstantiate = displayClass.hybridModelToInstantiate
		this.hybridModelToInstantiate = hybridModelToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	System.Void WriteToDisplayClass(ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass20_0& displayClass)
		  = this.
		displayClass. = 
		System.Single closestDistanceSq = this.closestDistanceSq
		displayClass.closestDistanceSq = closestDistanceSq
		Unity.Entities.Entity hybridModelToInstantiate = this.hybridModelToInstantiate
		displayClass.hybridModelToInstantiate = hybridModelToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.HybridModelSystem componentSystem, ProjectM.Hybrid.HybridModelSystem/<>c__DisplayClass20_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HybridModelSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass20_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hideable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Hideable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Hideable_0 = constant10
		this._ComponentDataFromEntity_Hideable_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn/ProjectM.Hybrid.RunWithoutJobSystem_00002628$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn <>c__DisplayClass_FindClosestModelToSpawn = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.HybridModelSystem/ProjectM.Hybrid.<>c__DisplayClass_FindClosestModelToSpawn>()
		return



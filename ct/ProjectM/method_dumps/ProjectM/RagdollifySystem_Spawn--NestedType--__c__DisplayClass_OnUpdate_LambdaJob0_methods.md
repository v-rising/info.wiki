Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RagdollDriven& ragdollDriven, ProjectM.Hybrid.HybridModelUser& hybridModelUser)

		if (constant8 == 0)
		    ulong local4 = 0

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 != False)

		            T item = .Item
		              = .
		        else
		        endif
                

		        ProjectM.HybridRagdoll item2 = .Item

		        Unity.Entities.Entity entity = this.Instantiate()

		        this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.RagdollifySystem_Spawn/<>c__DisplayClass3_0& displayClass)
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.RagdollifySystem_Spawn/<>c__DisplayClass3_0& displayClass)
		displayClass.spawnCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RagdollDriven ragdollDriven = .For(local5) //(Int32 i)

		    ProjectM.Hybrid.HybridModelUser hybridModelUser = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.RagdollifySystem_Spawn componentSystem, ProjectM.RagdollifySystem_Spawn/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RagdollifySystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant14
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.DeathRagdollForce> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Hybrid.DeathRagdollForce>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_DeathRagdollForce_1 = constant18
		this._ComponentDataFromEntity_DeathRagdollForce_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.HybridRagdoll> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.HybridRagdoll>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_HybridRagdoll_2 = constant20
		this._ComponentDataFromEntity_HybridRagdoll_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000016B6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RagdollifySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        if (boolean > False)

		            if (boolean > False)

		                .SetComponentData<ProjectM.Age>()
		            endif
                    

		            .SetComponentData<ProjectM.Attach>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BuffSystem_Spawn_Client/<>c__DisplayClass3_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BuffSystem_Spawn_Client/<>c__DisplayClass3_0& displayClass)
		displayClass.serverTime = constant1
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BuffSystem_Spawn_Client componentSystem, ProjectM.BuffSystem_Spawn_Client/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuffSystem_Spawn_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buffable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buffable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Buffable_0 = constant10
		this._ComponentDataFromEntity_Buffable_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000035E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BuffSystem_Spawn_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



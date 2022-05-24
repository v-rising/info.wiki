Type: <>c__DisplayClass_SpawnSleepingBuff_Update_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.SpawnSleepingBuff& spawnSleepingBuff)

		if (spawnSleepingBuff.JustSleeping == False)

		    System.Boolean boolean = this.HasComponent()

		    if (boolean != False)
		          = spawnSleepingBuff.

		        this.set_Item()
		    endif
            

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1847333B4
            endif
		    Unity.Mathematics.quaternion rotation = spawnSleepingBuff.Rotation

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    ProjectM.SpawnSleepingBuff spawnSleepingBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client
	System.Void ScheduleTimeInitialize(ProjectM.SpawnSleepingBuffSystem_Client componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(SpawnSleepingBuffSystem_Client componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant11
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity2 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Rotation_1 = constant13
		this._ComponentDataFromEntity_Rotation_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client/ProjectM.RunWithoutJobSystem_00000803$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client <>c__DisplayClass_SpawnSleepingBuff_Update_Client = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnSleepingBuffSystem_Client/ProjectM.<>c__DisplayClass_SpawnSleepingBuff_Update_Client>()
		return



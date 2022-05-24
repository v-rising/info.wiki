Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer>& respawnPointOwnerBuffer, ProjectM.Team& team)

		System.Int32 length = respawnPointOwnerBuffer.Length

		ProjectM.RespawnPointOwnerBuffer respawnPointOwnerBuffer = respawnPointOwnerBuffer.ElementAt(length) //(Int32 index)
		ulong local7 = 0
		  = respawnPointOwnerBuffer.

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (respawnPointOwnerBuffer == 0)
		    ulong local9 = 0

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean = .Exists(local9) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(local9) //(Entity entity)

		        if (boolean2 != False)

		            System.Boolean boolean3 = .HasComponent(local9) //(Entity entity)

		            if (boolean3 != False)

		                ProjectM.RespawnPoint item = .Item
		                ProjectM.PrefabGUID spawnSleepingBuff = item.SpawnSleepingBuff
		                System.Int32 version = item.RespawnPointOwner._Entity.Version

		                ProjectM.RespawnPoint item2 = .Item
		                ProjectM.NetworkedEntity respawnPointOwner = item2.RespawnPointOwner

		                [instruction error - managed method being called is null]

		                if (item2 == 0)
		                      = team.

		                    System.Boolean isAllies = .IsAllies()

		                    if (isAllies != False)
                                goto INSN_184699E96
                            endif
		                endif
                        

		                respawnPointOwnerBuffer.RemoveAtSwapBack(length) //(Int32 index)

		                INSN_184699E96:
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.VerifyRespawnPointConnectionsSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.VerifyRespawnPointConnectionsSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Team team = .For(local6) //(Int32 i)

		    this.OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.VerifyRespawnPointConnectionsSystem componentSystem, ProjectM.VerifyRespawnPointConnectionsSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(VerifyRespawnPointConnectionsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant13
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RespawnPoint> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.RespawnPoint>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_RespawnPoint_1 = constant15
		this._ComponentDataFromEntity_RespawnPoint_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return



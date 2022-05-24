Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RespawnPoint& respawnPoint, ProjectM.Team& team)
		Unity.Entities.Entity _Entity = respawnPoint.RespawnPointOwner._Entity
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    System.Boolean boolean = .Exists(_Entity) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(_Entity) //(Entity entity)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager2 = .EntityManager

		            System.Boolean boolean3 = .HasComponent<ProjectM.RespawnPointOwnerBuffer>(_Entity) //(Entity entity)

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<T> item = .Item

		                T item2 = .Item
		                  = .

		                System.Boolean boolean4 = .RespawnPointOwnerBufferContains()

		                if (boolean4 != False)
		                      = team.

		                    System.Boolean isAllies = .IsAllies()

		                    if (isAllies != False)
                                goto INSN_18187B0B8
                            endif
		                endif
                        
		                ulong local26 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]
		                  = boolean.
		                respawnPoint.RespawnPointOwner._Entity.Version = boolean

		                INSN_18187B0B8:
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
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

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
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

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RespawnPoint respawnPoint = .For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.VerifyRespawnPointConnectionsSystem componentSystem, ProjectM.VerifyRespawnPointConnectionsSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(VerifyRespawnPointConnectionsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant12
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.RespawnPointOwnerBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RespawnPointOwnerBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_RespawnPointOwnerBuffer_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.VerifyRespawnPointConnectionsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



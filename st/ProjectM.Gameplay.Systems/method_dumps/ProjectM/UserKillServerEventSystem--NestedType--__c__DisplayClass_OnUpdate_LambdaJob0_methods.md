Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DeathEvent& deathEvent)
		ulong local4 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
		    Unity.Entities.Entity killer = deathEvent.Killer

		    System.Boolean boolean2 = .HasComponent(killer) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1805B7499
            endif
		else
		endif
        
		ulong local9 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean != False)
            goto INSN_1805B75F2
        endif

		T item = .Item
		  = .

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_1805B75F2
        endif

		ProjectM.Network.NetworkId item2 = .Item
		Unity.Entities.Entity killer2 = deathEvent.Killer

		ProjectM.Network.NetworkId item3 = .Item

		T item4 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UserKillServerEvent>()

		INSN_1805B75F2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UserKillServerEventSystem/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UserKillServerEventSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DeathEvent deathEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UserKillServerEventSystem componentSystem, ProjectM.UserKillServerEventSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UserKillServerEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_0 = constant14
		this._ComponentDataFromEntity_PlayerCharacter_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_User_1 = constant18
		this._ComponentDataFromEntity_User_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_NetworkId_2 = constant20
		this._ComponentDataFromEntity_NetworkId_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000EB1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UserKillServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



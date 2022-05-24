Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.VampireDownedBuff& vampireDownedBuff, ProjectM.Buff& buff)
		ulong local4 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		    ulong local7 = 0

		    System.Boolean boolean2 = ProjectM.VampireDownedServerEventSystem.TryFindRootOwner()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent(local7) //(Entity entity)

		        if (boolean3 != False)

		            ProjectM.Network.NetworkId componentData = this.GetComponentData<ProjectM.Network.NetworkId>()

		            ProjectM.Network.NetworkId componentData2 = this.GetComponentData<ProjectM.Network.NetworkId>()

		            ProjectM.PlayerCharacter componentData3 = .GetComponentData<ProjectM.PlayerCharacter>()
		            System.Single single = componentData3.LastValidPosition.y

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		            if (boolean4 != False)
		                EntityCommandBufferSafe commandBuffer = this.commandBuffer

		                Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UserDownedServerEvent>()
		            endif
                    

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.PlayerCharacter>()

		            if (boolean5 == False)
                        goto INSN_1805B54C6
                    endif

		            System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.User>()

		            if (boolean6 == False)
                        goto INSN_1805B54C6
                    endif
		            EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		            Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.UserDownedServerEvent>()

		            INSN_1805B54C6:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.VampireDownedServerEventSystem/<>c__DisplayClass1_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.VampireDownedServerEventSystem/<>c__DisplayClass1_0& displayClass)
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.entityManager = constant1
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.VampireDownedBuff vampireDownedBuff = runtimes.For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(vampireDownedBuff, buff) //(VampireDownedBuff& vampireDownedBuff, Buff& buff)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.VampireDownedServerEventSystem componentSystem, ProjectM.VampireDownedServerEventSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(VampireDownedServerEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_0 = constant13
		this._ComponentDataFromEntity_PlayerCharacter_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.NetworkId> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.NetworkId>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_NetworkId_1 = constant15
		this._ComponentDataFromEntity_NetworkId_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.VampireDownedServerEventSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return



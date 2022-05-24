Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.ClanEvents_Client/CreateClan_Request& evt, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean isValid = ProjectM.Shared.FixedStringExtensions.IsValid()

		if (isValid != False)

		    System.Boolean isValid2 = ProjectM.Shared.FixedStringExtensions.IsValid()

		    if (isValid2 != False)

		        T item = .Item
		        Unity.Entities.Entity clanPrefab = this.clanPrefab
		          = .

		        Unity.Entities.Entity entity = this.Instantiate(clanPrefab) //(Entity e)

		        .AddAllies()
		        EntityCommandBufferSafe commandBuffer = this.commandBuffer
		        System.Int32 2 = 2

		        ProjectM.Gameplay.Clan.ClanSystem_Server.SetClanRole()
		          = evt.
		          = evt.
		          = evt.
		          = evt.

		        System.Guid guid = System.Guid.NewGuid()

		        this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		        EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/CreateClan_Response>()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		Unity.Entities.Entity clanPrefab = displayClass.clanPrefab
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.clanPrefab = clanPrefab
		this.spawnCommandBuffer = spawnCommandBuffer
		this.teamChecker = spawnCommandBuffer
		this.teamChecker = 
		this.teamChecker = spawnCommandBuffer
		this.teamChecker = 
		this.teamChecker = spawnCommandBuffer
		this.teamChecker = 
		this.teamChecker = spawnCommandBuffer
		this.teamChecker = 
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		Unity.Entities.Entity clanPrefab = this.clanPrefab
		displayClass.clanPrefab = clanPrefab
		displayClass.spawnCommandBuffer = constant2
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.ClanEvents_Client/CreateClan_Request createClan_Request = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(createClan_Request, fromCharacter) //(CreateClan_Request& evt, FromCharacter& fromCharacter)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Server componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant22
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_User_1 = constant25
		this._ComponentDataFromEntity_User_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


